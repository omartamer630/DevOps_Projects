# Docker Documentation (Single-Stage)

![Architecture](../drawing/architecture.png)

## The Problem

Running Spring PetClinic directly on a laptop depends on whatever Java and Maven versions happen to be installed locally. Different machines end up with different JDK versions or build behavior.

To solve this, we package the application and its build environment into a **Docker image** using a `Dockerfile`, so anyone can build and run the exact same app with two commands.

## The Single-Stage Dockerfile

Every instruction in a `Dockerfile` creates a **layer**. For this first step, we use a **single-stage** pattern with one base image (`maven:3.9-eclipse-temurin-25`) that has both Maven and Java 25 to build and run the app:

```Dockerfile
FROM maven:3.9-eclipse-temurin-25

WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src

RUN mvn package -DskipTests && mv target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Line-by-Line Explanation

- `FROM maven:3.9-eclipse-temurin-25`: picks the base image that already includes Maven 3.9 and Eclipse Temurin JDK 25, matching what PetClinic needs to compile and run.
- `WORKDIR /app`: creates `/app` inside the image and sets it as the working directory for the instructions that follow.
- `COPY pom.xml .` and `RUN mvn dependency:go-offline`: copies only the Maven descriptor first and downloads all dependencies. We do this *before* copying `src/` so Docker caches the dependency layer—if only Java source files change, Maven does not re-download everything on every rebuild.
- `COPY src ./src`: copies the application source code into `/app/src`.
- `RUN mvn package -DskipTests && mv target/*.jar app.jar`: compiles the code into a JAR file and renames it to `app.jar` so the entrypoint does not break if the version in `pom.xml` changes.
- `EXPOSE 8080`: documents that the application listens on port `8080`. It does not publish the port on the host, so we still pass `-p 8080:8080` when running the container.
- `ENTRYPOINT ["java", "-jar", "app.jar"]`: runs the JAR when the container starts.

### `.dockerignore`

We also keep a `.dockerignore` file (at `../app/.dockerignore`) to exclude local build outputs (`target/`), `.git/`, and `.env` from the Docker build context so builds stay fast and clean.

## Building and Running It

Run these commands from `01-docker-single-stage/`:

```bash
docker build -f docker/Dockerfile -t petclinic:0.1.0 ../../app
docker run -d --name petclinic -p 8080:8080 petclinic:0.1.0
```

Check that the application is up:

```bash
curl -s http://localhost:8080/actuator/health
# {"groups":["liveness","readiness"],"status":"UP"}
```

Then open `http://localhost:8080` in a browser.

To stop and remove the container:

```bash
docker rm -f petclinic
```

## Real Test Results (Baseline Audit)

After building and running `petclinic:0.1.0`, here is what we measured:

### 1. Image Size & Footprint

| Metric | Measured Result (`petclinic:0.1.0`) |
|---|---|
| Disk usage (`docker images`) | **1.61 GB** |
| Content size (`docker images`) | **600 MB** |
| Runtime user (`whoami`) | **`root`** (UID 0) |
| Build tools inside container | **Apache Maven 3.9.16** + full JDK 25 + shell |
| Unused files left inside image | `/root/.m2` (**407 MB**), `/app/src` (1.5 MB), `/app/target` (2.3 MB), `/app/pom.xml` |
| Actual application artifact | `/app/app.jar` (**64 MB**) |

Even though our compiled application (`app.jar`) is only **64 MB**, the single-stage image weighs **1.61 GB** on disk because Maven, the full JDK, source files, and **407 MB** of cached `.m2` dependencies all stay inside the final container.

```bash
docker images petclinic:0.1.0
# IMAGE             ID             DISK USAGE   CONTENT SIZE
# petclinic:0.1.0   6f1b81636772       1.61GB          600MB

docker exec petclinic whoami
# root

docker exec petclinic sh -c 'mvn -version | head -n 1 && du -sh /root/.m2 /app/src /app/target /app/app.jar'
# Apache Maven 3.9.16 (...)
# 407M    /root/.m2
# 1.5M    /app/src
# 2.3M    /app/target
# 64M     /app/app.jar
```

### 2. Temporary Local Database (H2 In-Memory)

Because no external database profile is configured in this single-container setup, Spring PetClinic falls back to its built-in **H2 in-memory database**, which lives only in the container's memory and is temporary:

1. Added a new pet owner (`Omar TempTest`) via `POST http://localhost:8080/owners/new` (HTTP `302`).
2. Searched `GET http://localhost:8080/owners?lastName=TempTest` -> **`Omar TempTest` found**.
3. Recreated the container (`docker rm -f petclinic && docker run -d --name petclinic -p 8080:8080 petclinic:0.1.0`).
4. Searched again -> **`has not been found`** — all data was lost when the container was replaced.

## Trade-Offs (Why We Improve This Next)

A single-stage `Dockerfile` is simple and quick to write, which makes it a great starting point, but our test results expose three real problems:

- **Bloated image (`1.61 GB` disk / `600 MB` content)**: Maven, the JDK, source code, and `407 MB` of `.m2` cache ship in the final image even though running the JAR only needs a JRE.
- **Runs as `root`**: if an attacker compromises the web app, they get `root` plus a shell and build tools inside the container.
- **Temporary in-memory database**: every container restart or recreation wipes all test/application data.

We fix image bloat and the `root` user next in [02-docker-multistage](../../02-docker-multistage/Docs/docker_guide.md) (multi-stage non-root JRE + optional Distroless), and then solve the temporary H2 database in [03-docker-compose-mysql](../../03-docker-compose-mysql/Docs/docker_guide.md) using **Docker Compose** + persistent **MySQL 9.7**.

## Reference
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker: Optimize cache usage in builds](https://docs.docker.com/build/cache/optimize/)
- [Docker CLI: docker build](https://docs.docker.com/reference/cli/docker/buildx/build/)
- [Docker CLI: docker run](https://docs.docker.com/reference/cli/docker/container/run/)
- [Spring PetClinic Upstream Repository](https://github.com/spring-projects/spring-petclinic)
