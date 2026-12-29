# PetClinic Multi-Stage Build & Docker Hub Publishing

Optimizing Spring PetClinic from a single-stage `1.61 GB` root image into a slim, non-root multi-stage build (`556 MB` JRE / `433 MB` optional Distroless) and publishing a versioned release to Docker Hub.

![Architecture](drawing/architecture.png)

## What I did
- Refactored `01-docker-single-stage`'s `Dockerfile` into multi-stage: `build`, `testing` (non-root JRE with shell), and optional `production` (non-root Distroless)
- Cut image disk usage from `1.61 GB` -> `556 MB` (-65%) / `433 MB` (-73%)
- Published versioned release (`1.0.0`) to Docker Hub using a Personal Access Token

## Run it
You need Git and Docker.

```bash
cd 02-docker-multistage
docker build -f docker/Dockerfile --target testing -t petclinic:test ../app
docker build -f docker/Dockerfile -t petclinic:prod ../app
docker run -d --name petclinic -p 8080:8080 petclinic:prod
```

Open http://localhost:8080

To stop and remove: `docker rm -f petclinic`

## Structure
- `../app/`: shared application source (at repo root)
- `docker/`: multi-stage Dockerfile and `.dockerignore`
- `Docs/`: detailed explanations and real size/trade-off comparisons
- `drawing/`: diagrams
- `lab/`: hands-on lab task

## Docs
- [Docker guide](Docs/docker_guide.md)

## Next steps
- Solve temporary in-memory H2 database data loss using Docker Compose + MySQL 9.7 in [03-docker-compose-mysql](../03-docker-compose-mysql/)

## Credits
Application: [Spring PetClinic](https://github.com/spring-projects/spring-petclinic), Apache 2.0. My work is the DevOps layer.
