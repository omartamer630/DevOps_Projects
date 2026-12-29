# Docker Documentation (Multi-Stage & Publishing)

![Architecture](../drawing/architecture.png)

## The Implementation of Dockerfile

In [01-docker-single-stage](../../01-docker-single-stage/Docs/docker_guide.md), we containerized Spring PetClinic using a single-stage Dockerfile. That worked, but it produced a **1.61 GB** image containing Maven, the full JDK, `407 MB` of `.m2` cache, and source code, and it ran as `root`.

Here we improve on that Dockerfile using the `multi-stage` pattern. Every line in the Dockerfile is a layer, so we start with `maven:3.9-eclipse-temurin-25` in a dedicated `build` stage to compile our source code, then copy only the JAR into a slim non-root runtime stage (with an optional Distroless stage for production hardening).

Why the `multi-stage` pattern?:
- so we can have multiple environment targets from the same Dockerfile
- it minimizes the size of the image by leaving Maven, JDK, and source code behind
- runs as a non-root user, with optional Distroless for a reduced attack surface

## Dockerfile Explanation

### Multiple environment

First let's see the 1st part from our Dockerfile:
```Dockerfile
FROM maven:3.9-eclipse-temurin-25 AS build

WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src

RUN mvn package -DskipTests
```
This 1st part builds our application. We use `FROM maven:3.9-eclipse-temurin-25` to attach the Maven + JDK 25 image, and `AS build` to give the stage a nickname.

We used `WORKDIR /app` to make a directory and `cd` into it.

Then we copied `pom.xml` first and ran `RUN mvn dependency:go-offline` to download the dependencies before copying `src/`. That way, Docker caches the dependency layer across rebuilds. After copying `src/`, `RUN mvn package -DskipTests` produces the JAR file we need.

Now let's see the 2nd part from our Dockerfile:

```Dockerfile
FROM eclipse-temurin:25-jre-noble AS testing
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
USER 10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

This stage's duty is to run our application for testing. Here we don't need to build anything, so we used `eclipse-temurin:25-jre-noble`, which has only the JRE on Ubuntu, without Maven or the JDK.

`COPY --from=build` copies the JAR file from the `build` stage. Only the JAR moves to this stage—Maven, the source code, and the `407 MB` `.m2` cache stay behind.

We used `USER 10001` to run the application as a non-root user because the default is `root`, so if someone breaks into the app, they don't get root inside the container.

`EXPOSE 8080` documents the port that the application listens on. It doesn't publish the port, so we still need `-p 8080:8080` when we run the container.

`ENTRYPOINT ["java", "-jar", "app.jar"]` is the command that runs when the container starts.

And the 3rd part *(optional Distroless bonus)*:

```Dockerfile
FROM gcr.io/distroless/java25-debian13:nonroot AS production
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
CMD ["app.jar"]
```

This stage is for hardened production. We used a Distroless image, which has what Java needs to run, without a shell or a package manager.

We didn't write `USER` here, because the `nonroot` tag already runs as a non-root user (`uid=65532`).

We wrote only `CMD ["app.jar"]`, because the image already has `java -jar` as its `ENTRYPOINT`. Docker puts them together, so the container runs `java -jar app.jar`.

We choose which stage to build with `--target`. If we don't write it, Docker builds the last stage (`production`):

```bash
docker build -f docker/Dockerfile --target testing -t petclinic:test ../app
docker build -f docker/Dockerfile -t petclinic:prod ../app
```

Using multi-stage doesn't mean we build all stages. Docker builds only the specified target and the stages it depends on. For example, `production` depends on `build`, so Docker builds `build` and `production` only.

## Image Size & Real Trade-Offs (Single-Stage vs. Multi-Stage)

We tested all three images side-by-side (`petclinic:0.1.0` from `01-docker-single-stage`, `petclinic:test` JRE, and optional `petclinic:prod` Distroless):

| Image | Build Type | Disk usage | Content size | Size reduction (Disk / Content) | User | Build tools & shell |
|---|---|---|---|---|---|---|
| `petclinic:0.1.0` | Single-stage (`maven:3.9-eclipse-temurin-25`) | **1.61 GB** | **600 MB** | Baseline | `root` (UID 0) | Shell, Maven 3.9.16, JDK 25, `407 MB` `/root/.m2`, `src/` |
| `petclinic:test` | Multi-stage JRE (`eclipse-temurin:25-jre-noble`) | **556 MB** | **165 MB** | **-65% / -72.5%** | Non-root (`uid=10001`) | Shell only (no Maven, no JDK, no `src/`, only `app.jar`) |
| `petclinic:prod` *(optional bonus)* | Multi-stage Distroless (`gcr.io/distroless/java25-debian13:nonroot`) | **433 MB** | **134 MB** | **-73% / -77.7%** | Non-root (`uid=65532`) | None (`sh` not found, no package manager, only `app.jar`) |

### What we observed in practice

- **Biggest size win comes from multi-stage (`1.61 GB` -> `556 MB`)**: separating the `build` stage from the runtime JRE immediately drops **~1.05 GB** of disk usage (and **435 MB** of compressed content) by leaving Maven, the JDK, `src/`, and `407 MB` of `/root/.m2` cache behind.
- **JRE vs. Distroless (`556 MB` -> `433 MB`)**: the size drop between `testing` and `production` is smaller (`123 MB` disk / `31 MB` content) because both include Java 25 and the `64 MB` JAR. The main advantage of Distroless is security (smaller attack surface), not just size.
- **Verification outputs**:
  - `petclinic:test`: `id` returned `uid=10001`, `/app` contained only `app.jar`, and `mvn` was not found.
  - `petclinic:prod`: container runs as UID `65532`, and attempting `docker exec <cid> sh` fails with:
    `exec: "sh": executable file not found in $PATH`.

### Summary of Trade-Offs

| Trade-Off | Single-Stage (`01-docker-single-stage`) | Multi-Stage JRE (`testing`) | Multi-Stage Distroless (`production`, optional) |
|---|---|---|---|
| Dockerfile simplicity | Simplest (1 stage) | Moderate (2 stages) | Slightly more config (3 stages / targets) |
| Image size & pull speed | Very heavy (`1.61 GB`) | Much lighter (`556 MB`) | Lightest (`433 MB`) |
| Security posture | Weak (`root` + Maven + JDK + shell) | Strong (non-root, JRE only) | Strongest (non-root, no shell or apt) |
| Live debugging | Easy (`docker exec sh`) | Easy (`docker exec sh`) | Harder (use `docker logs` or `testing` target) |

## Reduced attack surface

The optional `production` Distroless image has no shell and no package manager, so an attacker has fewer tools to use. The trade-off is that debugging is harder, because we can't `docker exec` into it with `bash`. We use `docker logs`, or the `testing` image.

Distroless doesn't mean zero vulnerabilities. It is still built from Debian packages, so we keep scanning it with Trivy.

## Publish The Docker Image

Until now, the image exists only on our machine. A server or a teammate can't use it. So we push it to a **registry**, which is a store for images. It is like GitHub, but for images instead of code. We use **Docker Hub**, the default registry of Docker.

### Image Naming

The name of an image tells Docker where to push it:

```
[HOST[:PORT]/]NAMESPACE/REPOSITORY[:TAG]

docker.io / <username> / petclinic : 1.0.0
  host       namespace   repository   tag
```

| Part | Meaning | If we don't write it |
|---|---|---|
| Host | The registry | `docker.io` (Docker Hub) |
| Namespace | A user or organization | `library` (official images) |
| Repository | The image name | Required |
| Tag | The version | `latest` |

So `<username>/petclinic:1.0.0` is enough, we don't need to write `docker.io`.

**Why not use `latest`?** It is only a name. It doesn't tell us which version is running, and it can change at any time, so rollback is hard.

| Tag | Example | Good for |
|---|---|---|
| Version | `1.0.0` | Releases |
| Git commit | `2054019` | Knowing exactly which code is inside |
| `latest` | `latest` | Quick tests only |

### Image Push into Registries

**1. Create an access token** in Docker Hub account settings. It works in place of the password, and we can delete it at any time.

**2. Log in.** When it asks for a password, paste the token:

```bash
docker login -u <username>
```

**3. Tag** the image. This doesn't copy it, it adds another name to it:

```bash
docker tag petclinic:prod <username>/petclinic:1.0.0
```

**4. Push:**

```bash
docker push <username>/petclinic:1.0.0
```

**5. Check** by pulling it:

```bash
docker pull <username>/petclinic:1.0.0
```

We can create the repository first in Docker Hub and choose **Public** or **Private**. A private repository doesn't appear in search.

## What's Still Missing (Solved Next)

Even though our image is now slim, non-root, and published to Docker Hub, running it as a standalone container still relies on Spring PetClinic's temporary in-memory H2 database—every restart wipes out saved data. We solve that in [03-docker-compose-mysql](../../03-docker-compose-mysql/Docs/docker_guide.md) using **Docker Compose**, **MySQL 9.7**, a user-defined bridge network, and a named Docker volume.

## Reference
- [Previous guide - Single-Stage Dockerfile](../../01-docker-single-stage/Docs/docker_guide.md)
- [Docker: Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker Hub Repositories](https://docs.docker.com/docker-hub/repos/)
- [Distroless](https://github.com/GoogleContainerTools/distroless)
