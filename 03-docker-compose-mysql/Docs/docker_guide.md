# Docker Compose, Networking & Persistent MySQL

![Architecture](../drawing/architecture.png)

## The Problem (Temporary In-Memory Database)

In [01-docker-single-stage](../../01-docker-single-stage/Docs/docker_guide.md) and [02-docker-multistage](../../02-docker-multistage/Docs/docker_guide.md), we packaged and optimized Spring PetClinic into a slim, non-root container image. However, running it as a standalone container still leaves one major gap:

- PetClinic falls back to its built-in **H2 in-memory database**, so every container restart or recreation wipes all saved pet owners and test data.
- Running a separate MySQL container by hand requires remembering network flags, volumes, environment variables, and startup order every time.

To fix this, we pair our multi-stage PetClinic image with a **MySQL 9.7** database, a **named Docker volume**, a **user-defined bridge network**, and a **healthcheck**, all orchestrated with one command using **Docker Compose**.

## Docker Compose

We describe both services (`petclinic` and `mysql`), the network, and the persistent volume in `docker/docker-compose.yml`:

```yaml
services:
  petclinic:
    build:
      context: ../../app
      dockerfile: ../03-docker-compose-mysql/docker/Dockerfile
      target: production
    env_file: ../../app/.env
    networks:
      - petclinic-network
    ports:
      - "8080:8080"
    depends_on:
      mysql:
        condition: service_healthy

  mysql:
    image: mysql:9.7
    env_file: ../../app/.env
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

- `build`: builds the image from our multi-stage Dockerfile (`target: production` or `testing`). `context: ../../app` is relative to the compose file, and `dockerfile` is relative to the context.
- `env_file`: passes the variables in `../../app/.env` (the shared `app/.env` at the repo root) into the container.
- `ports`: publishes port `8080`, so we can open `http://localhost:8080`.
- `depends_on` with `service_healthy`: the app doesn't start until MySQL is healthy.

### The `mysql` service

- `image: mysql:9.7`: we don't build it, we use the official image.
- `healthcheck`: runs `mysqladmin ping` to know when the database is ready. `$$` means the variable is read inside the container, not by Compose.
- `volumes`: keeps the data in `mysql-data`, so it stays after the container is removed.
- We didn't publish a port for MySQL, because only the app needs to reach it.

## Network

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

## The `.env` File

```sh
SPRING_PROFILES_ACTIVE=mysql
MYSQL_URL=jdbc:mysql://mysql:3306/petclinic
MYSQL_USER=petclinic
MYSQL_PASS=<password>
MYSQL_PASSWORD=<password>
MYSQL_ROOT_PASSWORD=<root-password>
MYSQL_DATABASE=petclinic
```

The app reads `MYSQL_PASS` and the MySQL image reads `MYSQL_PASSWORD`, so they must have the same value. We exclude `.env` from Git via `.gitignore` and never commit real passwords.

## Running It & Real Persistence Test

```bash
docker compose -f docker/docker-compose.yml up -d --build
docker compose -f docker/docker-compose.yml ps
docker compose -f docker/docker-compose.yml logs -f petclinic
docker compose -f docker/docker-compose.yml down
```

`down -v` also deletes the volume, so the data is lost.

### Measured Results: H2 Temp DB vs. Compose + MySQL

| Aspect | Standalone Container (`01` / `02`) | Docker Compose Stack (`03-docker-compose-mysql`) |
|---|---|---|
| Database | Built-in H2 (in-memory, temp) | `mysql:9.7` container + named volume `mysql-data` |
| Data after container recreate | **Lost** (`Omar TempTest` -> `has not been found`) | **Preserved** (`Omar PersistTest` survived `compose down` + `up`) |
| Startup coordination | Single container only | MySQL healthcheck passes `(healthy)` before `petclinic` starts |
| Networking & isolation | Single container | User-defined bridge (`petclinic` resolved to `172.19.0.3` via DNS); MySQL `3306` not published on host |
| Host exposed ports | `8080` | Only `8080` (`0.0.0.0:8080->8080/tcp`) |

**What we verified live:**
1. `docker compose up -d --build` started `mysql` first and waited until `mysql` reported `(healthy)` before starting `petclinic`.
2. `docker compose ps` confirmed only port `8080` was bound on the host, while `mysql` (`3306/tcp`) remained internal to `docker_petclinic-network`.
3. `curl -s http://localhost:8080/actuator/health` returned `{"groups":["liveness","readiness"],"status":"UP"}`.
4. Created owner `Omar PersistTest` (`POST /owners/new` -> HTTP `302`) -> search returned **`Omar PersistTest`**.
5. Ran `docker compose down` (removing containers & network while keeping `mysql-data`) and brought the stack back with `docker compose up -d`.
6. Searched again -> **`Omar PersistTest` was still found**, solving the temporary database problem from `01-docker-single-stage` and `02-docker-multistage`.

## Reference
- [Previous guide - Multi-Stage Dockerfile & Docker Hub](../../02-docker-multistage/Docs/docker_guide.md)
- [Docker Compose file specification](https://docs.docker.com/reference/compose-file/)
- [Docker Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [Docker Volumes](https://docs.docker.com/engine/storage/volumes/)
- [MySQL Official Docker Image](https://hub.docker.com/_/mysql)
- [Spring Boot Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Spring Boot Profiles](https://docs.spring.io/spring-boot/reference/features/profiles.html)
