# Containerizing Spring PetClinic (Single-Stage)

## _#week_one - Single-Stage Dockerization of Spring PetClinic_
<br>

**_duration: 1 week_**
<br><br>

ForgTech company wants to test your ability to write a clean Dockerfile by containerizing an application for the first time. This will help you build a good reputation.

The ForgTech Veterinary Services Platform team maintains a **Spring PetClinic** Java web application (Spring Boot 4.2.0, Maven, HTTP port `8080`). Right now, developers build and run it directly on their laptops, where differences in local JDK and Maven versions cause inconsistent builds across the team. As a first step into containerization, the team wants to package and run Spring PetClinic inside a **single-stage** Docker image and inspect its size, layers, and runtime footprint so they have a baseline to optimize in the next stage.

Therefore, you are requested to build and run a single-stage Docker container for Spring PetClinic with the following requirement specifications:

1. Use the upstream **Spring PetClinic** Java application running with its default embedded database on HTTP port `8080`.
2. Write a **single-stage** `Dockerfile` based on `maven:3.9-eclipse-temurin-25`.
3. Copy `pom.xml` and resolve Maven dependencies (`mvn dependency:go-offline`) before copying the `src` directory _i.e. so unchanged dependencies stay cached across rebuilds._
4. Package the application JAR inside the image (`mvn package -DskipTests`).
5. Expose port `8080` and configure the container entrypoint to run the packaged JAR.
6. Build the image with a clear semantic version tag _i.e. `petclinic:0.1.0`, never relying on `latest`_ and run the container publishing port `8080` on the host.

After building and running the container, test and inspect the result as follows:

1. **Application availability**: Query `http://localhost:8080/actuator/health` and confirm an `UP` status, and open the Spring PetClinic web UI in a browser.
2. **Layer caching**: Make a minor change under `src/` (without editing `pom.xml`), rebuild the image, and verify the Maven dependency layer is reused from cache.
3. **Baseline image audit**: Record the image size (`docker images`), inspect its layers (`docker history`), check what user the container runs as (`docker exec ... whoami`), and verify that Maven, the JDK, and source files remain inside the running container _i.e. baseline findings you will fix in the next lab._
<br><br>

Use Docker (with BuildKit) to deliver the setup and consider the below requirements specifications:

1. Keep the `Dockerfile` inside `docker/` and use `../app` (the shared `app/` directory at the repo root) as the Docker build context.
2. Add a `.dockerignore` file to keep local build outputs _i.e. `target/`_ and Git metadata out of the Docker build context.
3. Clean up stopped containers and unused build cache once verification is complete.
<br><br>

**Bonus**

1. Build an Architecture diagram of the single-stage build flow and host-to-container port mapping.
2. Build a personal document consisting of what you learn with deep details and resources _i.e. how Docker layer caching works, why single-stage images are bloated, and the security risks of shipping build tools as `root`, to assist you to get back and refresh your knowledge later._
3. Inspect the single-stage image with `docker history` or `dive` and identify the largest layers.
4. Scan the single-stage image with Trivy and record its baseline vulnerability count for comparison in the next lab.
<br><br>

### **References:**

- [Spring PetClinic Upstream Repository](https://github.com/spring-projects/spring-petclinic)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker: Optimize cache usage in builds](https://docs.docker.com/build/cache/optimize/)
- [Docker CLI: docker build](https://docs.docker.com/reference/cli/docker/buildx/build/)
- [Docker CLI: docker run](https://docs.docker.com/reference/cli/docker/container/run/)
- [Docker CLI: docker history](https://docs.docker.com/reference/cli/docker/image/history/)
- [Spring Boot Actuator Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
