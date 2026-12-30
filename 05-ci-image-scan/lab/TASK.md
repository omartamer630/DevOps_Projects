# Container Image Vulnerability Scanning in GitHub Actions CI

## _#week_five - Integrating Automated Image Scanning Before Registry Push_
<br>

**_duration: 1 week_**
<br><br>

ForgTech company wants to test your ability to embed container security directly into the CI pipeline by scanning every built image before it reaches the registry. This will help you build a good reputation.

Continuing from the [Week Four lab](../../04-ci-test-build-push/lab/TASK.md), the ForgTech Veterinary Services Platform team now has an automated CI pipeline that tests, builds, and pushes **Spring PetClinic** images on every merge. However, the security team flagged a critical gap: images are pushed straight to the registry without inspecting OS packages or bundled Java dependencies for known CVEs. A vulnerable base image or outdated library could be published and deployed unnoticed.

Therefore, you are requested to enhance the Week Four CI workflow by adding a **container image scan gate** (`get code → unit test → build docker → scan image → push`) with the following requirement specifications:

1. Create a new workflow at `.github/workflows/05-ci-image-scan.yml` extending the Week Four pipeline, and switch `.github/workflows/04-ci-test-build-push.yml` to `workflow_dispatch:` only _i.e. so older labs remain manually runnable without duplicating auto-runs on every push._
2. Keep the `unit-test` job (`./mvnw test` inside `app/` with Maven caching) as the first gate before building the Docker image.
3. **Build before pushing**: Build the multi-stage Spring PetClinic Docker image locally on the runner without pushing it to the registry yet _i.e. `push: false` and `load: true`, or export an OCI image archive between jobs._
4. **Scan image stage (`scan-image`)**: Scan the freshly built image using **Trivy** (`aquasecurity/trivy-action`) covering both OS packages and Java/application libraries (`vuln-type: os,library`).
5. **Enforce a vulnerability gate**: Configure Trivy to fail the pipeline (`exit-code: '1'`) when `CRITICAL` or `HIGH` vulnerabilities (with available fixes, or full severity enforcement) are detected _i.e. blocking the registry push completely._
6. **Publish scan findings**: Output a readable scan report (table or SARIF) and upload it either as a GitHub Actions artifact or to the repository's **Security → Code scanning** tab (`github/codeql-action/upload-sarif`).
7. **Conditional push after clean scan**: Push the commit-SHA-tagged image to the container registry **only** after both `unit-test` and `scan-image` succeed (and only on `push` to `main`).

After integrating image scanning into CI, test and verify the security gate as follows:

1. **Hardened image passes & pushes**: Run the pipeline against your non-root Distroless `production` target and confirm `unit-test → build → scan → push` succeeds end-to-end and publishes the image.
2. **Security gate blocks vulnerable images**: On a temporary test branch/PR, switch the runtime base image to an intentionally outdated image with known `HIGH`/`CRITICAL` CVEs, confirm Trivy fails the workflow, and verify the image is **not** pushed to the registry.
3. **Report & alert visibility**: Inspect the uploaded scan artifact or GitHub Code Scanning SARIF alerts and verify CVE IDs, severity levels, affected packages, and fixed versions are clearly visible.
4. **Runtime target comparison**: Compare the Trivy vulnerability counts between your `testing` (Ubuntu JRE) target and `production` (Distroless) target to observe the attack-surface reduction in CI.
<br><br>

Use GitHub Actions, Docker Buildx, and Trivy to deliver the setup and consider the below requirements specifications:

1. Never push an image to the registry before scanning it—every published tag must come from a verified scan.
2. Configure least-privilege `permissions:` _i.e. grant `security-events: write` only when uploading SARIF to GitHub Code Scanning._
3. If any CVE exception is needed in `.trivyignore`, document the justification and expiration date—never blindly suppress all findings to force a green build.
4. Remove any temporary intentionally vulnerable branch or test commit once verification is complete.
<br><br>

**Bonus**

1. Build an Architecture diagram of the updated CI pipeline illustrating how the Trivy scan gate sits between Docker build and registry push.
2. Build a personal document consisting of what you learn with deep details and resources _i.e. CVEs, CVSS severity thresholds, OS vs. language dependency scanning, `ignore-unfixed` trade-offs, and Distroless vs. JRE scan results, to assist you to get back and refresh your knowledge later._
3. Generate an **SBOM** (Software Bill of Materials in CycloneDX or SPDX format) using Trivy or Syft and upload it as a build artifact alongside each release.
4. Separate `build`, `scan`, and `push` into distinct jobs by exporting the built image as a compressed tarball/OCI archive artifact instead of running all three steps in a single job.
<br><br>

### **References:**

- [Previous lab - Week Four Automated Build, Test & Docker Push](../../04-ci-test-build-push/lab/TASK.md)
- [Aqua Security Trivy Documentation](https://trivy.dev/latest/docs/)
- [Trivy GitHub Action (`aquasecurity/trivy-action`)](https://github.com/aquasecurity/trivy-action)
- [GitHub Docs: Uploading a SARIF file to GitHub](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/uploading-a-sarif-file-to-github)
- [GitHub Actions: Storing and sharing data from a workflow](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-artifacts)
- [Docker Buildx: Exporting and loading images](https://docs.docker.com/build/exporters/)
