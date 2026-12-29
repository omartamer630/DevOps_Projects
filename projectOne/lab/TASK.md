# Containerizing Spring PetClinic with Docker

## _#week_one - Containerizing and Publishing Spring PetClinic with Docker_
<br>

**_duration: 1 week_**
<br><br>

ForgTech company wants to test your ability to write clean Docker configurations by containerizing and publishing an application stack. This will help you build a good reputation.

The ForgTech Veterinary Services Platform team maintains a **Spring PetClinic** Java web application (Spring Boot 4.2.0, Maven, port `8080`) that developers currently run directly on laptops with an in-memory database. Every restart wipes out test data, local JDK/Maven differences cause inconsistent builds, an early container prototype shipped build tools as `root` and failed internal security review, and teammates have no versioned image to pull.

Therefore, you are requested to containerize Spring PetClinic with a hardened multi-stage build, run it alongside a persistent **MySQL 9.7** database using Docker Compose, and publish a versioned release to **Docker Hub** with the following requirement specifications:

1. Use the upstream **Spring PetClinic** application running with its MySQL profile active instead of the default in-memory database.
2. Build a multi-stage `Dockerfile` where a dedicated `build` stage compiles the JAR with Maven and Java 25, structuring dependency resolution before source copy _i.e. so unchanged dependencies stay cached across rebuilds._
3. Provide two selectable runtime targets from the same `Dockerfile`, both listening on port `8080`:
   - `testing`: Java 25 JRE image with a shell for troubleshooting, running as a non-root user.
   - `production` (default target): minimal non-root Distroless Java 25 image with no shell or package manager _i.e. to reduce attack surface._
4. Define a single-command Docker Compose stack running the `production` target alongside `mysql:9.7` with a named Docker volume _i.e. so database records survive container restarts and recreations._
5. Attach both services to a user-defined Docker bridge network so the app connects to MySQL via its service name on port `3306` _i.e. never `localhost` or a hardcoded container IP._
6. Publish only port `8080` on the host; do **not** publish MySQL port `3306` to the host.
7. Configure a MySQL health check and prevent the application container from starting until MySQL reports healthy.
8. Authenticate to **Docker Hub** using a personal access token _i.e. not your account password_, tag the `production` image with an explicit semantic version _i.e. `1.0.0`, never `latest`_, and push it to a Docker Hub repository.

After building, running, and pushing the stack, test and verify the deployment as follows:

1. **Multi-stage targets & security**: Build both `testing` and `production` targets, compare their sizes, confirm both run as non-root, verify interactive shell access works in `testing`, and confirm no shell exists in `production`.
2. **Healthy startup & availability**: Start the Compose stack from a clean state, confirm MySQL passes its health check before PetClinic starts, query `http://localhost:8080/actuator/health` for `UP`, and open the web UI.
3. **Data persistence**: Add a new pet owner in the web UI, tear down the containers while keeping the named volume, bring the stack back up, and verify the owner is still searchable.
4. **Network isolation & DNS**: Inspect the user-defined bridge network to verify both containers are attached and resolve each other by service name, and confirm port `3306` is not bound on the host.
5. **Registry pullability**: Delete the locally tagged release image and pull the versioned tag back from Docker Hub.
<br><br>

Use Docker (with BuildKit) and Docker Compose v2 to deliver the setup and consider the below requirements specifications:

1. Externalize the active Spring profile, JDBC URL, database name, and database credentials in an `.env` file loaded by Compose _i.e. never hardcode secrets in the `Dockerfile` or Compose file._
2. Ensure matching database credentials between Spring PetClinic and the official MySQL image _i.e. note they expect different environment variable names for the user password._
3. Exclude the real `.env` file via `.gitignore`, provide a sanitized `.env.example` with placeholders only, and confirm no secrets exist in Git history or built image layers.
4. Clean up stopped containers, networks, test volumes, unused images/cache, and any temporary Docker Hub token once verification is complete.
<br><br>

**Bonus**

1. Build an Architecture diagram of the deployment resources _i.e. multi-stage build, Docker Hub delivery, bridge network, container DNS, port publishing, and persistent volume._
2. Build a personal document consisting of what you learn with deep details and resources _i.e. multi-stage trade-offs, debugging distroless containers, bridge vs. host networking, and semantic tags vs. `latest`, to assist you to get back and refresh your knowledge later._
3. Restrict Spring Boot Actuator web exposure via environment configuration to only `health` and `info`.
4. Split environment variables so the application container never receives the database root password, and add a `.dockerignore` file to keep local build outputs and secrets out of the build context.
5. Scan both `testing` and `production` images with Trivy and compare vulnerability counts and image sizes.
<br><br>

### **References:**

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
