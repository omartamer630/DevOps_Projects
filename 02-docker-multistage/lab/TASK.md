# Multi-Stage Docker Builds & Publishing Spring PetClinic

## _#week_two - Optimizing Spring PetClinic with Multi-Stage Builds & Docker Hub_
<br>

**_duration: 1 week_**
<br><br>

ForgTech company wants to test your ability to optimize and publish a production-grade container image by improving on your previous Dockerfile. This will help you build a good reputation.

Continuing from the [Week One lab](../../01-docker-single-stage/lab/TASK.md), the ForgTech Veterinary Services Platform team audited the single-stage **Spring PetClinic** image (`1.61 GB` on disk) and identified three problems: Maven, the full JDK, source files, and `407 MB` of `.m2` cache all remain inside the runtime image; the container runs as `root` and failed internal security review; and teammates on other machines still lack a versioned image published to a registry.

Therefore, you are requested to refactor the Week One single-stage `Dockerfile` into a **multi-stage** build and publish a versioned release to **Docker Hub** with the following requirement specifications:

1. Refactor the Week One single-stage `Dockerfile` into a **multi-stage** `Dockerfile`:
   - `build` stage: uses `maven:3.9-eclipse-temurin-25` to cache dependencies (`pom.xml` before `src/`) and package the JAR.
   - runtime stage: uses a slim Java 25 JRE image _i.e. `eclipse-temurin:25-jre-noble`_ and copies only the compiled JAR from `build` _i.e. excluding Maven, the JDK, `.m2` cache, and source files._
2. Run the runtime container as a **non-root user** _i.e. `USER 10001`_ and expose port `8080`.
3. Build the multi-stage image locally and run it publishing port `8080` on the host.
4. Authenticate to **Docker Hub** using a personal access token _i.e. not your account password._
5. Tag the optimized runtime image with an explicit semantic version _i.e. `<username>/petclinic:1.0.0`, never relying on `latest`_ and push it to Docker Hub.

After refactoring, running, and pushing the image, test and verify the improvements as follows:

1. **Image size reduction**: Compare your new multi-stage image size against the Week One single-stage image (`1.61 GB` disk / `600 MB` content) and confirm a major size drop.
2. **Runtime footprint & security**: Run `id` / `whoami` inside the container to verify it runs as non-root (`10001`), inspect `/app` to verify only `app.jar` is present, and confirm `mvn` is not installed.
3. **Application availability**: Query `http://localhost:8080/actuator/health` for `UP` and open the Spring PetClinic web UI in a browser.
4. **Registry pullability**: Delete the locally tagged release image (`docker rmi`) and pull `<username>/petclinic:1.0.0` back from Docker Hub.
<br><br>

Use Docker (with BuildKit) to deliver the setup and consider the below requirements specifications:

1. Keep the `Dockerfile` inside `docker/` and use `../app` (the shared `app/` directory at the repo root) as the build context.
2. Never hardcode Docker Hub tokens or credentials in files or Git history.
3. Clean up stopped containers, unused images/cache, and any temporary Docker Hub token once verification is complete.
<br><br>

**Bonus**

1. **Optional Distroless production target**: Extend your multi-stage `Dockerfile` with dual runtime targets—keeping the JRE stage as `testing` (with a shell for debugging) and adding a minimal non-root **Distroless** Java 25 image (`gcr.io/distroless/java25-debian13:nonroot`) as the default `production` target; confirm `docker exec ... sh` fails (no shell) and compare sizes across single-stage, JRE, and Distroless.
2. Build an Architecture diagram illustrating the multi-stage build stages, target selection, and Docker Hub push/pull flow.
3. Build a personal document consisting of what you learn with deep details and resources _i.e. measured trade-offs between single-stage, JRE, and optional Distroless, plus why semantic tags beat `latest`, to assist you to get back and refresh your knowledge later._
4. Scan your Week One single-stage image, multi-stage JRE image, and optional Distroless image with Trivy and compare vulnerability counts and image sizes.
<br><br>

### **References:**

- [Previous lab - Week One Single-Stage Dockerization](../../01-docker-single-stage/lab/TASK.md)
- [Spring PetClinic Upstream Repository](https://github.com/spring-projects/spring-petclinic)
- [Docker: Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker Hub Repositories](https://docs.docker.com/docker-hub/repos/)
- [GoogleContainerTools Distroless Images](https://github.com/GoogleContainerTools/distroless)
- [Spring Boot Actuator Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
