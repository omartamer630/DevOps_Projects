# DevOps Projects

My DevOps learning journey. I learn by building projects, and I document what I learn along the way: the concepts, the decisions, and why I made them.

## Projects

| # | Project | What I learned | Tools | Docs |
|---|---|---|---|---|
| 1 | [PetClinic (Single-Stage)](01-docker-single-stage/) | Single-stage Dockerfile, layer caching, image audit, temp H2 DB | Docker | [Docker guide](01-docker-single-stage/Docs/docker_guide.md) |
| 2 | [PetClinic (Multi-Stage + Publishing)](02-docker-multistage/) | Multi-stage builds, non-root JRE, optional Distroless, Docker Hub publishing | Docker, Docker Hub | [Docker guide](02-docker-multistage/Docs/docker_guide.md) |
| 3 | [PetClinic + MySQL (Compose)](03-docker-compose-mysql/) | Docker Compose, bridge networking, healthchecks, named volumes, `.env` hygiene | Docker Compose, MySQL | [Docker guide](03-docker-compose-mysql/Docs/docker_guide.md) |

## Future Labs

| Project | Focus | Tools | Docs |
|---|---|---|---|
| [PetClinic + Nexus Registry](future-labs/docker-nexus-registry/) | Self-hosted Docker registry, RBAC, immutable tags, local pull/push benchmarks | Docker, Compose, MySQL, Nexus | [Lab task](future-labs/docker-nexus-registry/lab/TASK.md) |

## How each project is organized

```text
DevOps_Projects/
├── app/            # shared application source
└── projectName/
    ├── docker/     # Dockerfile and Compose file
    ├── Docs/       # what I learned, explained step by step
    ├── drawing/    # architecture diagrams
    └── lab/        # hands-on lab task
```

Folders depend on the project. A project may add others, such as CI/CD, Kubernetes or Terraform.

## How I document

- Start with the problem, then the tool that solves it
- Explain the commands and configuration I used
- Note the trade-offs
- List references

## Note

Some applications are open-source projects that I use for practice. Each project keeps the original license and credits. My work is the DevOps layer.
