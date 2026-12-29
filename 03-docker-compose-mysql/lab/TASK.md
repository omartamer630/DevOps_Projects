# Orchestrating Spring PetClinic & MySQL with Docker Compose

## _#week_three - Multi-Container Stack with Compose, Networking & Persistent MySQL_
<br>

**_duration: 1 week_**
<br><br>

ForgTech company wants to test your ability to orchestrate a multi-container application with persistent storage and isolated networking by building on top of your optimized image. This will help you build a good reputation.

Continuing from the [Week Two lab](../../02-docker-multistage/lab/TASK.md), the ForgTech Veterinary Services Platform team now has a slim, non-root multi-stage **Spring PetClinic** image published on Docker Hub. However, running it as a standalone container still uses the temporary in-memory H2 database—every container restart or recreation wipes out test records, slowing down QA and demos.

Therefore, you are requested to connect Spring PetClinic to a persistent **MySQL 9.7** database using **Docker Compose** with the following requirement specifications:

1. Reuse your Week Two multi-stage **Spring PetClinic** image (non-root JRE or optional Distroless) and run it with its **MySQL profile** active instead of the default in-memory H2 database.
2. Define a single-command `docker/docker-compose.yml` running the `petclinic` service alongside an official `mysql:9.7` database service.
3. Persist MySQL database files in a named Docker volume _i.e. `mysql-data` mounted at `/var/lib/mysql`_ so application records survive container stops, restarts, and recreations.
4. Attach both services to a user-defined Docker bridge network so `petclinic` connects to MySQL via Docker's built-in DNS using the database service name on port `3306` _i.e. never `localhost` or a hardcoded container IP._
5. Publish only port `8080` on the host for web access; do **not** publish MySQL port `3306` to the host.
6. Configure a health check on the `mysql` service verifying MySQL is accepting connections, and use `depends_on` (`condition: service_healthy`) to prevent `petclinic` from starting until MySQL reports healthy.

After starting the Compose stack, test and verify the setup as follows:

1. **Ordered, healthy startup**: Start the Compose stack from a clean state (`docker compose up -d --build`) and confirm MySQL passes its health check before `petclinic` starts.
2. **Application availability**: Query `http://localhost:8080/actuator/health` for `UP` and open the web UI in a browser.
3. **Data persistence (solving the temp H2 DB problem)**: Add a new pet owner through the web UI, tear down the containers while keeping the named volume (`docker compose down`), start the stack again (`docker compose up -d`), and confirm the owner is still searchable.
4. **Network isolation & DNS**: Inspect the user-defined bridge network, confirm both containers are attached and resolve each other by service name (`getent hosts petclinic`), and verify port `3306` is not published on the host.
<br><br>

Use Docker Compose v2 to deliver the setup and consider the below requirements specifications:

1. Externalize the active Spring profile, JDBC connection URL, database name, and database credentials in an `.env` file loaded by Compose _i.e. never hardcode secrets in the Compose file or Dockerfile._
2. Ensure matching database credentials between Spring PetClinic and the official MySQL image _i.e. note PetClinic reads `MYSQL_PASS` while MySQL reads `MYSQL_PASSWORD`._
3. Exclude the real `.env` file via `.gitignore`, provide a sanitized `.env.example` with placeholders only, and confirm no secrets appear in Git history or image layers.
4. Clean up stopped containers, networks, and test volumes (`docker compose down -v`) once verification is complete.
<br><br>

**Bonus**

1. Build an Architecture diagram of the Compose stack _i.e. Docker host boundary, user-defined bridge network, container DNS flow, port publishing, and persistent named volume._
2. Build a personal document consisting of what you learn with deep details and resources _i.e. comparing temporary H2 vs. persistent MySQL volumes, bridge vs. host networking, and healthcheck startup ordering, to assist you to get back and refresh your knowledge later._
3. Restrict Spring Boot Actuator web exposure via environment configuration to only `health` and `info`.
4. Split environment variables into separate files so the `petclinic` container never receives `MYSQL_ROOT_PASSWORD`.
<br><br>

### **References:**

- [Previous lab - Week Two Multi-Stage Docker Builds & Publishing](../../02-docker-multistage/lab/TASK.md)
- [Docker Compose file specification](https://docs.docker.com/reference/compose-file/)
- [Docker Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [Docker Volumes](https://docs.docker.com/engine/storage/volumes/)
- [MySQL Official Docker Image](https://hub.docker.com/_/mysql)
- [Spring Boot Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Spring Boot Profiles](https://docs.spring.io/spring-boot/reference/features/profiles.html)
- [Spring Boot Actuator Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
