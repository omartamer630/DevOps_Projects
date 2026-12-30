# PetClinic + Local Nexus Docker Registry

Migrating the Spring PetClinic + MySQL 9.7 Compose stack off public Docker Hub to a self-hosted **Sonatype Nexus Repository 3** local Docker registry, and testing the practical advantages of a local registry.

![Architecture](drawing/architecture.png)

## What I did
- Deployed Sonatype Nexus Repository 3 (`sonatype/nexus3`) with a persistent named volume (`nexus-data`)
- Configured a private **Docker (hosted)** repository with Docker Bearer Token Realm (RBAC) and **Disable redeploy** (immutable tags)
- Pushed versioned multi-stage PetClinic releases (`localhost:<port>/petclinic:1.0.0`, `1.0.1`) and deployed via Docker Compose pulling directly from Nexus
- Tested access control, tag immutability & rollback, pull speed & layer reuse vs. Docker Hub, local-only deploys, and registry persistence

## Structure
- `../../app/`: shared application source (at repo root)
- `docker/`: multi-stage Dockerfile and Compose file
- `Docs/`: notes and explanations
- `drawing/`: architecture diagram
- `lab/`: [Week Four lab task](lab/TASK.md)

## Docs
- [Lab task](lab/TASK.md)

## Previous project
- Built on [03-docker-compose-mysql](../../03-docker-compose-mysql/)

## Credits
Application: [Spring PetClinic](https://github.com/spring-projects/spring-petclinic), Apache 2.0. My work is the DevOps layer.
