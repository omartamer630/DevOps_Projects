# Containerizing and Publishing Spring PetClinic with Docker

## _#week_One - Multi-Stage Containers, Isolated Compose Networking, and Registry Publishing_

**_duration: 1 week_**

---

## Scenario

At **ForgTech**, the Veterinary Services Platform team maintains a Java web application based on **Spring PetClinic**. Until recently, engineers built and launched the service directly on their laptops using an embedded in-memory database. That workflow is now breaking down across the team:

- Every restart wipes out test records, slowing down QA and feature demos.
- Differences between local JDK and Maven installations cause inconsistent builds between developers.
- An early container prototype shipped full build tools inside the image and ran as `root`, which failed ForgTech's internal security review.
- Teammates on other machines have no reliable, versioned container artifact to pull and run.

Your team has been asked to containerize the application cleanly, run it alongside a persistent MySQL database on an isolated container network, and publish a versioned production image to Docker Hub.

---

## Requirements

1. **Application Packaging and Runtime Profile**
   - Use the upstream **Spring PetClinic** Java application (Spring Boot 4.2.0, Maven build, HTTP port `8080`).
   - Run the application with its MySQL database profile active instead of the default in-memory database.

2. **Multi-Stage Container Image with Dual Runtime Targets**
   - Build the application artifact from source inside a dedicated build stage so that build tools, source files, and temporary Maven artifacts are excluded from all runtime images.
   - Structure dependency resolution and source compilation so unchanged dependencies are cached across rebuilds.
   - Provide two selectable runtime targets from the same image definition, both listening on port `8080`:
     - **Testing target**: based on a Java 25 JRE image with a shell available for troubleshooting, running as a non-root user.
     - **Production target** (default target when no target is specified): based on a minimal non-root distroless Java 25 image with no shell or package manager to reduce attack surface.

3. **Multi-Container Stack with Persistent Storage**
   - Define a single-command Docker Compose setup that runs the production application image alongside a **MySQL 9.7** database service.
   - Store MySQL database files in a named Docker volume so application data survives container stops, restarts, and recreations.

4. **Network Isolation and Minimal Port Exposure**
   - Place both services on a user-defined Docker bridge network so the application reaches the database via Docker's built-in DNS using the database service name on port `3306` (never `localhost` or a hardcoded container IP).
   - Publish only port `8080` on the host so users can access the web application.
   - Do **not** publish the MySQL port to the host.

5. **Health-Based Startup Ordering**
   - Configure a health check on the database service that verifies MySQL is accepting connections.
   - Prevent the application container from starting until the database reports healthy.

6. **Externalized Configuration and Secrets Hygiene**
   - Supply the active Spring profile, JDBC connection URL, database name, and database credentials through an external environment file loaded by Compose—never hardcoded in the image definition or Compose file.
   - Ensure the credentials used by the application and the database match (note that Spring PetClinic's MySQL profile and the official MySQL image expect different variable names for the user password).
   - Exclude the real environment file from Git so secrets are never committed to version control.

7. **Versioned Image Publishing**
   - Authenticate to **Docker Hub** using a personal access token rather than your account password.
   - Tag the production image with an explicit semantic version (for example, `1.0.0`) rather than relying on `latest`, and push it to a Docker Hub repository so another machine can pull that exact release.

---

## Verification

Demonstrate that your solution satisfies every requirement with the following checks:

1. **Multi-stage targets and security posture**: Build both the testing and production targets. Show their image sizes, confirm the production image is smaller, confirm both run as a non-root user, confirm interactive shell access works in the testing image, and confirm no shell exists in the production image.
2. **Ordered, healthy startup**: Start the Compose stack from a clean state and confirm the database passes its health check before the application container starts.
3. **Application availability**: Query `/actuator/health` on `http://localhost:8080` and confirm an `UP` status, and open the web interface in a browser.
4. **Data persistence**: Create a new pet owner through the web UI, tear down the containers while keeping the named volume, start the stack again, and confirm the new owner is still searchable.
5. **Network isolation and DNS**: Inspect the user-defined bridge network, confirm both containers are attached and resolve each other by service name, and verify port `3306` is not bound on the host.
6. **Registry pullability**: Remove the locally tagged release image and pull the versioned tag back from Docker Hub.
7. **Secrets hygiene**: Confirm your real environment file is ignored by Git and that no real credentials appear in your commit history or built image layers.

---

## Technical Specifications

| Area | Specification |
|---|---|
| Application | Spring PetClinic (Java 17+, Spring Boot 4.2.0, Maven) |
| Build & Runtime JDK | Java 25 (Maven + Eclipse Temurin JDK/JRE for build/testing; Distroless Java 25 non-root for production) |
| Application Port | `8080` (TCP, published to host) |
| Database | Official `mysql:9.7` image, port `3306` (TCP, internal to bridge network only) |
| Container Tooling | Docker Engine (with BuildKit) and Docker Compose v2 |
| Container Registry | Docker Hub (`docker.io`) |
| Operating System | Linux (or any Docker-capable OS) |

---

## Deliverables

1. A Git repository containing your container image definition, Compose orchestration file, `.gitignore` rules, and a sanitized example environment file (placeholders only, no real passwords).
2. A link to your published, versioned image repository on Docker Hub.
3. Verification evidence (terminal outputs and/or screenshots) covering all seven verification checks above.
4. Any completed Bonus deliverables.

---

## Cleanup

When you finish testing and capturing verification evidence:

- Stop and remove the Compose stack (containers and custom bridge network).
- Remove the named database volume once you no longer need the test data, and prune unused local build cache or images to reclaim disk space.
- Revoke any temporary Docker Hub access token you created if it is no longer needed.

> **Cost Warning**: Running containers locally incurs no infrastructure charges. Docker Hub's free personal tier includes unlimited public repositories and one private repository (subject to pull rate limits). Do not upgrade to a paid Docker Hub plan or provision paid private repositories beyond the free tier unless required.

---

## Bonus

Go one step beyond the core requirements:

1. **Architecture Diagram**: Create an architecture diagram (for example, in Excalidraw) showing the multi-stage build stages, registry delivery, Docker host boundary, user-defined bridge network, container DNS flow, port publishing, and persistent volume mount.
2. **Personal Learning Document**: Write a concise engineering note documenting the trade-offs you observed—multi-stage target design, debugging a distroless container without a shell, bridge vs. host networking, and why semantic tags beat `latest`.
3. **Restrict Actuator Endpoints**: Limit Spring Boot Actuator web exposure via environment configuration to only `health` and `info` instead of exposing all endpoints by default.
4. **Least-Privilege Environment Separation & Build Context Hygiene**: Split the environment variables so the application container never receives the database root password, and configure a `.dockerignore` file to keep local build outputs and secret files out of the Docker build context.
5. **Container Vulnerability Scanning**: Scan both your testing and production images with a container vulnerability scanner (such as Trivy) and compare the vulnerability counts and image sizes between the two runtimes.

---

## References

- [Spring PetClinic Upstream Repository](https://github.com/spring-projects/spring-petclinic)
- [Docker: Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker Compose file specification](https://docs.docker.com/reference/compose-file/)
- [Docker Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [Docker Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Docker Hub Repositories](https://docs.docker.com/docker-hub/repos/)
- [GoogleContainerTools Distroless Images](https://github.com/GoogleContainerTools/distroless)
- [MySQL Official Docker Image](https://hub.docker.com/_/mysql)
- [Spring Boot Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Spring Boot Profiles](https://docs.spring.io/spring-boot/reference/features/profiles.html)
- [Spring Boot Actuator Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
