# Automating Build, Test & Docker Push with GitHub Actions CI

## _#week_four - Continuous Integration Pipeline: Unit Test, Docker Build & Registry Push_
<br>

**_duration: 1 week_**
<br><br>

ForgTech company wants to test your ability to automate application testing, container builds, and image publishing by introducing Continuous Integration on top of your containerized stack. This will help you build a good reputation.

Continuing from the [Week Three lab](../../03-docker-compose-mysql/lab/TASK.md), the ForgTech Veterinary Services Platform team now runs **Spring PetClinic** with a persistent **MySQL 9.7** Compose stack, but developers still run Maven tests, build Docker images, and push releases manually from their laptops. Manual builds lead to skipped tests, inconsistent local environments, and untraceable image tags. As the first CI milestone, the team wants every commit to automatically run unit tests, build the multi-stage Docker image, and push a versioned image to a container registry only when tests pass.

Therefore, you are requested to build a **GitHub Actions CI** workflow (`get code → unit test → build docker → push to registry`) with the following requirement specifications:

1. Create a GitHub Actions workflow at `.github/workflows/04-ci-test-build-push.yml` triggered automatically on `push` and `pull_request` to `main`, scoped with `paths:` filters _i.e. `app/**`, `04-ci-test-build-push/**`, and `.github/workflows/04-ci-test-build-push.yml`_ plus `workflow_dispatch` for manual runs.
2. **Get code & Unit Test job (`unit-test`)**: Check out the repository (`actions/checkout`), configure Java 25 (`actions/setup-java` with Maven dependency caching for `app/pom.xml`), and execute Spring PetClinic unit tests (`./mvnw test` inside `app/`).
3. **Build & Push job (`build-and-push`)**: Require the unit test job to succeed first (`needs: unit-test`) _i.e. so failing tests immediately block Docker builds and registry pushes._
4. Reuse your multi-stage **Spring PetClinic** `Dockerfile` inside `04-ci-test-build-push/docker/` and build the image in CI using Docker Buildx (`docker/setup-buildx-action` and `docker/build-push-action`) with `app/` as the build context.
5. Authenticate to a container registry (**Docker Hub** or **GitHub Container Registry / GHCR**) using GitHub Actions Secrets (`secrets.*`) or `GITHUB_TOKEN` _i.e. never hardcoding tokens or passwords._
6. Tag the built image with immutable, traceable tags _i.e. the Git commit SHA (`sha-<short-sha>`) alongside an optional branch or semantic tag, never relying solely on `latest`_ and push the image **only** on `push` events to `main` _i.e. pull requests must build and validate the Dockerfile without pushing._

After setting up the CI workflow, test and verify the pipeline as follows:

1. **Automated CI trigger on commit**: Push a minor change under `app/` on `main` (or merge a PR) and confirm GitHub Actions triggers automatically and executes `unit-test` followed by `build-and-push`.
2. **Fail-fast quality gate**: Open a feature branch/PR with an intentionally broken unit test, verify `unit-test` fails, and confirm `build-and-push` is skipped so broken code never produces a published image.
3. **Pull Request safety (build without push)**: Fix the test on the PR branch, verify both `unit-test` and the Docker build succeed, and confirm no image is pushed to the registry before merging.
4. **Registry pullability & traceability**: After merging to `main`, confirm the new commit-SHA-tagged image exists in the registry, pull it locally (`docker pull`), run it, and verify `/actuator/health` returns `UP`.
<br><br>

Use GitHub Actions and Docker Buildx to deliver the setup and consider the below requirements specifications:

1. Keep the lab's `Dockerfile` and `.dockerignore` inside `04-ci-test-build-push/docker/` and the live workflow file inside `.github/workflows/04-ci-test-build-push.yml`.
2. Configure least-privilege workflow `permissions:` and `concurrency:` _i.e. cancelling superseded runs on the same PR/branch._
3. Never hardcode registry credentials or personal access tokens in workflow YAML, Dockerfiles, or Git history; store them in GitHub Repository Secrets.
4. Clean up any temporary broken-test branch and local test containers once verification is complete.
<br><br>

**Bonus**

1. Build an Architecture diagram of the CI pipeline flow _i.e. Git commit/PR trigger, runner checkout, Maven unit test gate, Docker Buildx multi-stage build, and conditional registry push._
2. Build a personal document consisting of what you learn with deep details and resources _i.e. GitHub Actions triggers, `paths:` filters, `needs:` job dependencies, Maven/Buildx caching, and why SHA tags beat `latest`, to assist you to get back and refresh your knowledge later._
3. Enable GitHub Actions cache for Docker Buildx (`cache-from: type=gha` and `cache-to: type=gha,mode=max`) and compare cold vs. warm CI build times.
4. Publish Maven Surefire test results as a workflow summary or test report artifact so reviewers can inspect failed tests directly in the Actions UI.
<br><br>

### **References:**

- [Previous lab - Week Three Docker Compose & Persistent MySQL](../../03-docker-compose-mysql/lab/TASK.md)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Actions: Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub Actions: Building and testing Java with Maven](https://docs.github.com/en/actions/tutorials/build-and-test-code/java-with-maven)
- [Docker: Build and push Docker images with GitHub Actions](https://docs.docker.com/build/ci/github-actions/)
- [GitHub Container Registry (GHCR) Documentation](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [GitHub Actions: Using Secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
