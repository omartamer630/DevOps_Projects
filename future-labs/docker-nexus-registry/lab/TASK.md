# Local Docker Registry with Sonatype Nexus

## _#week_four - Migrating Spring PetClinic to a Local Nexus Docker Registry_
<br>

**_duration: 1 week_**
<br><br>

ForgTech company wants to test your ability to deliver a clean, self-hosted container registry workflow by building on top of your previous deployment. This will help you build a good reputation.

Continuing from the [Week Three lab](../../../03-docker-compose-mysql/lab/TASK.md), the ForgTech Platform team has reviewed the containerized **Spring PetClinic** + **MySQL 9.7** Compose stack and decided to stop pushing proprietary application images to public Docker Hub. Before moving fully off Docker Hub, they want to host a local **Sonatype Nexus Repository** registry and test the real advantages of a local registry _i.e. privacy & access control, tag immutability, faster local pulls, layer reuse, and deploying without relying on an external registry._

Therefore, you are requested to deploy a local Nexus Docker registry, migrate the Spring PetClinic image and Compose workflow to it, and verify its advantages with the following requirement specifications:

1. Deploy **Sonatype Nexus Repository 3** (`sonatype/nexus3`) locally with a named Docker volume mounted at `/nexus-data` _i.e. so repositories, users, and pushed images survive container restarts._
2. Expose the Nexus web UI on port `8081` and configure a separate dedicated connector port for Docker registry traffic _i.e. `8082` or `5000`._
3. Create a **Docker (hosted)** repository in Nexus bound to the dedicated connector port.
4. Activate the **Docker Bearer Token Realm** and block anonymous pull/push access.
5. Create a dedicated least-privilege Nexus user and role for Docker push/pull operations _i.e. avoid using the default `admin` account._
6. Set the hosted repository deployment policy to **Disable redeploy** _i.e. to enforce tag immutability._
7. Configure your local Docker Engine to communicate with the local Nexus connector _i.e. via TLS or an explicit local `insecure-registries` configuration_ and authenticate using `docker login`.
8. Tag your multi-stage PetClinic runtime image with an explicit semantic version _i.e. `localhost:<port>/petclinic:1.0.0`, never `latest`_ and push it to your local Nexus registry.
9. Update your Docker Compose setup so the `petclinic` service pulls and runs the versioned image directly from your local Nexus registry instead of rebuilding from source or pulling from Docker Hub.

After provisioning Nexus and pushing the image, test and verify the advantages of the local registry as follows:

1. **Access control**: Log out of the local registry and confirm unauthenticated `docker pull` and `docker push` fail, then log back in with your dedicated Nexus user and confirm both succeed.
2. **Tag immutability & rollback**: Make a small change, rebuild, and attempt to push again under `1.0.0` to verify Nexus rejects the overwrite; then publish a second version (`1.0.1` or `1.1.0`), deploy it via Compose, and roll back to `1.0.0`.
3. **Pull speed & layer reuse**: Delete local copies of the PetClinic image and compare the pull time from local Nexus against pulling your Week Two image from Docker Hub, and verify unchanged layers report `Layer already exists` when pushing the second release.
4. **Local-only deployment**: Remove all local `petclinic` images, start the Compose stack pulling solely from Nexus (without `--build`), and verify `/actuator/health` returns `UP` and MySQL data persists.
5. **Registry persistence**: Stop and recreate the Nexus container while keeping its named volume, and confirm the repository config and pushed versions are still intact.
<br><br>

Use Docker and Docker Compose to deliver the setup and consider the below requirements specifications:

1. Keep the Week Three application architecture intact _i.e. multi-stage non-root image (JRE or optional Distroless), `mysql:9.7` on an internal bridge network with healthcheck and named volume, only port `8080` published for the app._
2. Never hardcode Nexus credentials, Docker auth tokens, or database passwords in Dockerfiles, Compose files, or Git history.
3. Exclude real `.env` files via `.gitignore` and provide a sanitized `.env.example`.
4. Clean up temporary containers, volumes, and any temporary `insecure-registries` daemon entry once verification is done.
<br><br>

**Bonus**

1. Build an Architecture diagram of the deployment resources and local registry push/pull flow.
2. Build a personal document consisting of what you learn with deep details and resources _i.e. comparing Docker Hub vs. local Nexus (measured pull times, privacy, immutability, and resource trade-offs) to assist you to get back and refresh your knowledge later._
3. Add a Nexus **Docker (proxy)** repository for Docker Hub and combine hosted + proxy under a **Docker (group)** repository to cache upstream images like `mysql:9.7` and avoid Docker Hub pull rate limits.
4. Place a reverse proxy (Nginx or Traefik) with a locally trusted TLS certificate in front of Nexus so Docker pushes/pulls over HTTPS without `insecure-registries`.
5. Scan each PetClinic image with Trivy before pushing it to Nexus.
<br><br>

### **References:**

- [Previous lab - Week Three Docker Compose & Persistent MySQL](../../../03-docker-compose-mysql/lab/TASK.md)
- [Sonatype Nexus: Private Registry for Docker](https://help.sonatype.com/en/private-registry-for-docker.html)
- [Sonatype Nexus: Docker Registry Overview](https://help.sonatype.com/en/docker-registry.html)
- [Sonatype Nexus: Repository Management & Deployment Policy](https://help.sonatype.com/en/repository-management.html)
- [Sonatype Nexus 3 Official Docker Image](https://hub.docker.com/r/sonatype/nexus3)
- [Docker CLI: docker login](https://docs.docker.com/reference/cli/docker/login/)
- [Docker CLI: docker image push](https://docs.docker.com/reference/cli/docker/image/push/)
- [Docker Daemon: Insecure Registries](https://docs.docker.com/reference/cli/dockerd/#insecure-registries)
- [Docker Compose file specification](https://docs.docker.com/reference/compose-file/)
