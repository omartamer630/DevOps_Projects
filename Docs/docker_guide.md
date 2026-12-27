# Docker Documentation

## The Implementation of Dockerfile

We all know to create an image for our app we need to use Dockerfile to set the instruction it needs.

Every Line in the Dockerfile is known as Layer. So i firstly i choosed the base image `maven:3.9-eclipse-temurin-25` so it can be compatible with petclinic dependency (Java(jre) and Maven) and made this stage known as a `builder`. why named like that? so it build my src code.

i choosed to use `multi-stage` Pattern. Why this pattern?:
- so i can have Multiple environment of image from the same dockerfile
- it minimize the size of the image
- Reduced Attack surface using Distroless

## Dockerfile Explanation

###  Multiple environment

First lets see 1st part from our Dockerfile
```Dockerfile
FROM maven:3.9-eclipse-temurin-25 AS build

WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src

RUN mvn package -DskipTests
```
This 1st part its duty is to build our application, first we attached the right image that code need it to run the application, our application uses maven a Java framework. so we used `FORM maven:3.9-eclipse-temurin-25` to attach the image, and `AS build` to give it a nickname.

We used `WORKDIR /app` to make a directory and `cd` into it.

Then I copied, via `COPY`, the file that has the dependencies. In Maven it is called `pom.xml`, so we write `COPY pom.xml .`, which means copy the `pom.xml` file, and we used a dot (`.`) as the destination path. We used `COPY` a second time to copy the `src` code into the container.


Then we used `RUN` to run specific commands, and we used it twice. The first time, `RUN mvn dependency:go-offline` is the command we ran to download the dependencies that `pom.xml` lists. The second time, we wrote it after copying the source code into the container. Here `RUN mvn package -DskipTests` builds the code, after we have downloaded the dependencies and copied the source files, it produces the JAR file that we can run later.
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

`COPY --from=build` copies the JAR file from the `build` stage, here is one use of the nickname of the stage we use it to take a specific thing from a previous build.So only the JAR moves to this stage. Maven, the source code and the downloaded dependencies folder stay behind.

We used `USER 10001` to runs the application as a non-root user because the default is Root users, so if someone breaks into the app, they don't get root inside the container.

`EXPOSE 8080` documents the port that the application listens on. It doesn't publish the port, so we still need `-p 8080:8080` when we run the container.

`ENTRYPOINT ["java", "-jar", "app.jar"]` is the command that runs when the container starts.

And the 3rd part:

```Dockerfile
FROM gcr.io/distroless/java25-debian13:nonroot AS production
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
CMD ["app.jar"]
```

This stage is for production. We used a distroless image, which has what Java needs to run, without a shell or a package manager.

We didn't write `USER` here, because the `nonroot` tag already runs as a non-root user.

We wrote only `CMD ["app.jar"]`, because the image already has `java -jar` as its `ENTRYPOINT`. Docker puts them together, so the container runs `java -jar app.jar`.

We choose which stage to build with `--target`. If we don't write it, Docker builds the last stage, which is `production`.

```bash
docker build -f docker/Dockerfile --target testing -t petclinic:test app/
docker build -f docker/Dockerfile -t petclinic:prod app/
```

Using multi-stage doesn't mean we build all stages. We build only the specified stage and the stages that it depends on. For example, the `production` stage depends on `build`, so Docker builds the `build` and `production` stages only.

## Image size

| Image | Disk usage | Content size |
|---|---|---|
| `petclinic:test` | 556MB | 165MB |
| `petclinic:prod` | 433MB | 134MB |

The difference isn't very big, because both images contain Java and our JAR. The goal of using Distroless is to reduce the attack surface.

## Reduced attack surface

The production image has no shell and no package manager, so an attacker has fewer tools to use. The trade-off is that debugging is harder, because we can't `docker exec` into it with `bash`. We use `docker logs`, or the testing image.

Distroless doesn't mean zero vulnerabilities. It is still built from Debian packages, so we keep scanning it with Trivy.


## Docker Compose
 
The app needs a database, so instead of running two containers by hand, we describe both of them in `docker/docker-compose.yml` and run them with one command.
 
```yaml
services:
  petclinic:
    build:
      context: ../app
      dockerfile: ../docker/Dockerfile
      target: production
    env_file: ../app/.env
    networks:
      - petclinic-network
    ports:
      - "8080:8080"
    depends_on:
      mysql:
        condition: service_healthy
 
  mysql:
    image: mysql:9.7
    env_file: ../app/.env
    networks:
      - petclinic-network
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p$$MYSQL_ROOT_PASSWORD"]
      interval: 5s
      timeout: 5s
      retries: 20
      start_period: 30s
    volumes:
      - mysql-data:/var/lib/mysql
 
networks:
  petclinic-network:
 
volumes:
  mysql-data:
```
 
### The `petclinic` service
 
- `build`: builds the image from our Dockerfile. `context: ../app` is relative to the compose file, `dockerfile` is relative to the context, and `target: production` chooses the stage.
- `env_file`: passes the variables in `app/.env` into the container.
- `ports`: publishes port `8080`, so we can open `http://localhost:8080`.
- `depends_on` with `service_healthy`: the app doesn't start until MySQL is healthy.
 
### The `mysql` service
 
- `image: mysql:9.7`: we don't build it, we use the official LTS image.
- `healthcheck`: runs `mysqladmin ping` to know when the database is ready. `$$` means the variable is read inside the container, not by Compose.
- `volumes`: keeps the data in `mysql-data`, so it stays after the container is removed.
- We didn't publish a port for MySQL, because only the app needs to reach it.
 
### Network

**The problem:** every container has its own isolated network namespace: its own IP address and its own `localhost`. So `localhost` inside the `petclinic` container means the `petclinic` container itself, not MySQL. The two containers need a network between them.

**What we did:**

```yaml
networks:
  petclinic-network:
```

Both services join `petclinic-network`. Compose creates it as a `bridge` network, which is like a virtual switch inside our machine. Docker shows it as `docker_petclinic-network`, because Compose adds the project name (the folder of the compose file).

**How the app finds the database:** Docker has a built-in DNS server. On a user-defined network, it translates the service name to the container's IP address:

```
MYSQL_URL=jdbc:mysql://mysql:3306/petclinic
                       ^^^^^ service name, not an IP
```

The IP address can change when the container is recreated, but the name stays the same. It is like calling a friend by their saved contact name instead of memorizing the number.

![Docker Network](../drawing/Docker%20Network.png)

- Only port `8080` is published, so the browser can reach the app.
- `petclinic` reaches MySQL inside the network using the name `mysql`.
- MySQL has no published port.
- The volume is storage, not part of the network.

**Publishing ports:** containers on the same network can reach each other's ports without `ports:`. We publish only `8080`, so we can open the app from the browser. MySQL isn't reachable through a published port.

### Network types we could use

| Driver | What it does | When to use it |
|---|---|---|
| `bridge` (user-defined) | A private network on one host, with DNS by name | Our case: app and database on one machine |
| `bridge` (default) | The network that `docker run` uses if we don't choose one. No DNS by name | Quick tests only |
| `host` | The container uses the host's network directly, with no isolation | When network performance matters, or the app needs many ports |
| `none` | No network except loopback | Jobs that must be fully isolated |
| `overlay` | Connects containers across several Docker hosts | Docker Swarm |
| `macvlan` | Gives the container its own MAC address, so it looks like a physical device | Old applications that expect to be on the physical network |
| `ipvlan` | Like `macvlan`, but containers share the host's MAC address | Networks that need control over IP addressing and VLANs |

**Why not the default bridge?** We would have to use IP addresses, and unrelated containers on it can talk to our database.

**Why not `host`?** It is written as `network_mode: host`. We would lose isolation, the service name `mysql` would no longer work, and two containers couldn't use the same port.

There is no best driver. It depends on where the containers run and how much isolation we need.

**Try it yourself:**

```bash
docker network ls
docker network inspect docker_petclinic-network
docker compose -f docker/docker-compose.yml exec mysql getent hosts petclinic
```

### The `.env` file
 
```sh
SPRING_PROFILES_ACTIVE=mysql
MYSQL_URL=jdbc:mysql://mysql:3306/petclinic
MYSQL_USER=petclinic
MYSQL_PASS=<password>
MYSQL_PASSWORD=<password>
MYSQL_ROOT_PASSWORD=<root-password>
MYSQL_DATABASE=petclinic
```
 
The app reads `MYSQL_PASS` and the MySQL image reads `MYSQL_PASSWORD`, so they must have the same value. We don't commit this file.
 
### Running it
 
```bash
docker compose -f docker/docker-compose.yml up -d --build
docker compose -f docker/docker-compose.yml ps
docker compose -f docker/docker-compose.yml logs -f petclinic
docker compose -f docker/docker-compose.yml down
```
 
`down -v` also deletes the volume, so the data is lost.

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


## Reference
- [Docker: Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Distroless](https://github.com/GoogleContainerTools/distroless)
