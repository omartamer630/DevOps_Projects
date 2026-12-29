# PetClinic Single-Stage Container

First step containerizing Spring PetClinic with a single-stage Dockerfile.

![Architecture](drawing/architecture.png)

## What I did
- Single-stage Dockerfile using `maven:3.9-eclipse-temurin-25`
- Dependency layer caching (`pom.xml` before `src/`)
- Runs the packaged JAR on port `8080` with its default embedded database

## Run it
You need Git and Docker.

```bash
cd 01-docker-single-stage
docker build -f docker/Dockerfile -t petclinic:0.1.0 ../../app
docker run -d --name petclinic -p 8080:8080 petclinic:0.1.0
```

Open http://localhost:8080

To stop and remove: `docker rm -f petclinic`

## Structure
- `../app/`: shared application source (at repo root)
- `docker/`: single-stage Dockerfile
- `Docs/`: notes and explanations
- `drawing/`: diagrams
- `lab/`: hands-on lab task

## Docs
- [Docker guide](Docs/docker_guide.md)
- [Run guide](Docs/Petclinic_run_guide.md)

## Next steps
- Refactor to a multi-stage non-root build and publish to Docker Hub in [02-docker-multistage](../02-docker-multistage/)
- Solve temporary H2 database data loss using Compose + MySQL in [03-docker-compose-mysql](../03-docker-compose-mysql/)

## Credits
Application: [Spring PetClinic](https://github.com/spring-projects/spring-petclinic), Apache 2.0. My work is the DevOps layer.
