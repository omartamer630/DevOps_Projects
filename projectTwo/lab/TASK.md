# Containerizing Spring PetClinic with a Local Nexus Docker Registry

## _#week_two - Multi-Stage Containers, Isolated Compose Networking, and Self-Hosted Nexus Registry_

**_duration: 1 week_**

---

## Scenario

At **ForgTech**, the Veterinary Services Platform team is preparing to deploy its **Spring PetClinic** web application inside an internal network where company security policy prohibits pushing proprietary application images to public third-party registries such as Docker Hub.

Right now, the team faces four operational bottlenecks:

- Running the Java app directly on workstations against an in-memory database loses test data on every restart and causes inconsistent local JDK/Maven builds.
- Previous container experiments bundled build tools and ran as `root`, failing ForgTech's security review.
- Services need to communicate privately without exposing database ports on the host.
- Developers and staging servers need a self-hosted, authenticated internal Docker registry so versioned release images stay inside ForgTech's infrastructure.

Your task is to containerize Spring PetClinic using a hardened multi-stage build, run it alongside a persistent MySQL database on an isolated Docker bridge network, and publish versioned production images to a self-hosted local **Sonatype Nexus Repository** Docker registry.

---

## Requirements

1. **Application Packaging and Runtime Profile**
   - Use the upstream **Spring PetClinic** Java application (Spring Boot 4.2.0, Maven build, HTTP port `8080`).
   - Run the application with its MySQL database profile active instead of the default in-memory database.

2. **Multi-Stage Container Image with Dual Runtime Targets**
   - Build the application artifact from source inside a dedicated build stage so build tools, source code, and temporary Maven artifacts are excluded from all runtime images.
   - Structure dependency resolution and source compilation so unchanged dependencies remain cached across rebuilds.
   - Provide two selectable runtime targets from the same image definition, both listening on port `8080`:
     - **Testing target**: based on a Java 25 JRE image with a shell available for troubleshooting, running as a non-root user.
     - **Production target** (default target when no target is specified): based on a minimal non-root distroless Java 25 image with no shell or package manager to reduce attack surface.

3. **Multi-Container Stack with Persistent Storage**
   - Define a single-command Docker Compose setup that runs the production application image alongside a **MySQL 9.7** database service.
   - Persist MySQL database files in a named Docker volume so application data survives container stops, restarts, and recreations.

4. **Network Isolation and Minimal Port Exposure**
   - Attach both application and database services to a user-defined Docker bridge network so the application reaches MySQL via Docker's built-in DNS using the database service name on port `3306` (never `localhost` or a hardcoded IP address).
   - Publish only port `8080` on the host for web access.
   - Do **not** publish the MySQL port to the host.

5. **Health-Based Startup Ordering**
   - Configure a health check on the database service that verifies MySQL is accepting connections.
   - Prevent the application container from starting until the database reports healthy.

6. **Externalized Configuration and Secrets Hygiene**
   - Supply the active Spring profile, JDBC connection URL, database name, and database credentials through an external environment file loaded by Compose—never hardcoded inside the image definition or Compose file.
   - Ensure the credentials used by the application and the database match (note that Spring PetClinic's MySQL profile and the official MySQL image expect different variable names for the user password).
   - Exclude the real environment file from Git so secrets are never committed to version control.

7. **Self-Hosted Local Nexus Docker Registry and Versioned Publishing**
   - Deploy a local **Sonatype Nexus Repository** instance with persistent storage for Nexus data.
   - Configure a **Docker (hosted)** repository in Nexus with a dedicated Docker repository connector port (separate from the Nexus web UI port) and activate the **Docker Bearer Token Realm** so Docker clients can authenticate.
   - Configure your local Docker Engine to communicate with your local Nexus registry connector (either via TLS or an explicit local insecure-registry configuration if using plain HTTP locally).
   - Authenticate to the local Nexus registry using Nexus credentials (do not allow unauthenticated pushes).
   - Tag the production image with your local Nexus registry host and connector port plus an explicit semantic version (for example, `1.0.0`, never relying on `latest`), and push it to Nexus.

---

## Verification

Demonstrate that your solution satisfies every requirement with the following checks:

1. **Multi-stage targets and security posture**: Build both the testing and production targets. Show their image sizes, confirm the production image is smaller, confirm both run as a non-root user, confirm interactive shell access works in the testing target, and confirm no shell exists in the production target.
2. **Ordered, healthy startup**: Start the Compose stack from a clean state and confirm the database passes its health check before the application container starts.
3. **Application availability**: Query `/actuator/health` on `http://localhost:8080` and confirm an `UP` status, and open the web interface in a browser.
4. **Data persistence**: Create a new pet owner through the web UI, tear down the containers while keeping the named volume, start the stack again, and confirm the new owner is still searchable.
5. **Network isolation and DNS**: Inspect the user-defined bridge network, confirm both containers are attached and resolve each other by service name, and verify port `3306` is not bound on the host.
6. **Local Nexus registry push and pull**: Confirm the versioned image appears inside your Nexus Docker hosted repository (UI or catalog), remove the locally tagged image from your Docker host, and pull that exact version back from your local Nexus registry.
7. **Secrets hygiene**: Confirm your real environment file is ignored by Git and that no real credentials appear in your commit history or built image layers.

---

## Technical Specifications

| Area | Specification |
|---|---|
| Application | Spring PetClinic (Java 17+, Spring Boot 4.2.0, Maven) |
| Build & Runtime JDK | Java 25 (Maven + Eclipse Temurin JDK/JRE for build/testing; Distroless Java 25 non-root for production) |
| Application Port | `8080` (TCP, published to host) |
| Database | Official `mysql:9.7` image, port `3306` (TCP, internal to bridge network only) |
| Local Registry | Sonatype Nexus Repository 3 (`sonatype/nexus3`), Docker (hosted) repository on a dedicated connector port with persistent volume |
| Container Tooling | Docker Engine (with BuildKit) and Docker Compose v2 |
| Operating System | Linux (or any Docker-capable OS) |

---

## Deliverables

1. A Git repository containing your container image definition, Compose orchestration file(s), `.gitignore` rules, and a sanitized example environment file (placeholders only, no real passwords).
2. Verification evidence (terminal outputs and/or screenshots) covering all seven verification checks above, including the image listed inside your local Nexus Docker hosted repository and a successful pull after deleting the local tag.
3. Any completed Bonus deliverables.

---

## Cleanup

When you finish testing and capturing verification evidence:

- Stop and remove the application Compose stack (containers and custom bridge network) and your local Nexus container.
- Remove the named database and Nexus data volumes once you no longer need the stored records or pushed images, and prune unused local images and build cache to reclaim disk space.
- If you added a temporary local insecure-registry entry to your Docker daemon configuration, remove it and restart Docker once finished.

> **Cost & Resource Warning**: Everything runs locally with no cloud or registry fees. However, Sonatype Nexus Repository, MySQL, and multi-stage Java images require several gigabytes of local disk space and RAM (plan for at least 2–4 GB of RAM available for Nexus alongside the application stack).

---

## Bonus

Go one step beyond the core requirements:

1. **Architecture Diagram**: Create an architecture diagram (for example, in Excalidraw) illustrating the multi-stage build, local Nexus registry push/pull flow, Docker host boundary, user-defined bridge network, container DNS, port publishing, and persistent volumes.
2. **Personal Learning Document**: Write a concise engineering note comparing a self-hosted Nexus registry against a hosted public registry like Docker Hub, along with the trade-offs of distroless images, bridge vs. host networking, and semantic tagging.
3. **TLS Termination in Front of Nexus**: Place a reverse proxy (such as Nginx or Traefik) with a locally trusted TLS certificate in front of your Nexus Docker connector so Docker pushes and pulls over HTTPS without an insecure-registry exception.
4. **Nexus Docker Proxy and Group Repository**: Add a Docker (proxy) repository caching upstream images from Docker Hub and combine your hosted and proxy repositories under a single Docker (group) repository.
5. **Runtime & Image Hardening**: Restrict Spring Boot Actuator web exposure to only `health` and `info`, split app and database environment variables with a `.dockerignore`, and scan your images with a vulnerability scanner (such as Trivy) before pushing to Nexus.

---

## References

- [Spring PetClinic Upstream Repository](https://github.com/spring-projects/spring-petclinic)
- [Sonatype Nexus: Private Registry for Docker](https://help.sonatype.com/en/private-registry-for-docker.html)
- [Sonatype Nexus: Docker Registry Overview](https://help.sonatype.com/en/docker-registry.html)
- [Sonatype Nexus 3 Official Docker Image](https://hub.docker.com/r/sonatype/nexus3)
- [Docker: Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker Compose file specification](https://docs.docker.com/reference/compose-file/)
- [Docker Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [Docker Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Docker CLI: docker image push](https://docs.docker.com/reference/cli/docker/image/push/)
- [Docker Daemon: Insecure Registries](https://docs.docker.com/reference/cli/dockerd/#insecure-registries)
- [GoogleContainerTools Distroless Images](https://github.com/GoogleContainerTools/distroless)
- [MySQL Official Docker Image](https://hub.docker.com/_/mysql)
- [Spring Boot Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Spring Boot Profiles](https://docs.spring.io/spring-boot/reference/features/profiles.html)
- [Spring Boot Actuator Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
