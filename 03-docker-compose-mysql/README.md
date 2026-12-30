# PetClinic + MySQL with Docker Compose

Orchestrating the multi-stage Spring PetClinic container alongside a persistent MySQL 9.7 database using Docker Compose, a user-defined bridge network, health-based startup ordering, and a named volume.

![Architecture](drawing/architecture.png)

![Docker network](drawing/Docker%20Network.png)

## What I did
- Solved the temporary H2 in-memory DB issue from `01` & `02` by pairing PetClinic with `mysql:9.7` + named volume `mysql-data`
- User-defined Docker bridge network with built-in container DNS (`mysql:3306`)
- MySQL healthcheck with `depends_on: condition: service_healthy`
- Only port `8080` is published on the host; MySQL stays internal

## Run it
You need Git and Docker with the Compose plugin.

```bash
git clone https://github.com/omartamer630/DevOps_Projects.git
cd DevOps_Projects/03-docker-compose-mysql
cp ../app/.env.example ../app/.env   # set your passwords
docker compose -f docker/docker-compose.yml up -d --build
```

Open http://localhost:8080

To stop: `docker compose -f docker/docker-compose.yml down` (`-v` also deletes the data)

## Structure
- `../app/`: shared application source (at repo root)
- `docker/`: multi-stage Dockerfile and Compose file
- `Docs/`: detailed explanations
- `drawing/`: diagrams
- `lab/`: hands-on lab task

## Docs
- [Docker guide](Docs/docker_guide.md)
- [Run guide](Docs/Petclinic_run_guide.md)

## Next steps
- Migrate image publishing and Compose pulls to a self-hosted local Nexus registry in [docker-nexus-registry](../future-labs/docker-nexus-registry/)
- Image scanning with Trivy

## Credits
Application: [Spring PetClinic](https://github.com/spring-projects/spring-petclinic), Apache 2.0. My work is the DevOps layer.
