# Portfolio

A static portfolio website served by Nginx in Docker.

## GitHub Actions

The workflow at `.github/workflows/test-runner.yml` runs on pushes to `main` and can also be started manually. It uses a GitHub-hosted Ubuntu runner and:

1. Checks that the application and Docker files are present.
2. Builds the Docker image.
3. Validates the Nginx configuration.
4. Starts the image and smoke-tests the homepage, CSS, JavaScript, and security header.
5. On `main` only, logs in to Docker Hub and publishes the image.

The workflow does not deploy to or replace a container on the machine that runs GitHub Actions.

### Configure Docker Hub credentials

In the GitHub repository, open **Settings → Secrets and variables → Actions** and add:

| Secret | Value |
| --- | --- |
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | A Docker Hub access token with permission to push to the repository |

The destination image is:

```text
vigneshsivasubramaniyan/vignesh-portfolio
```

The workflow publishes three tags after a successful test:

```text
vigneshsivasubramaniyan/vignesh-portfolio:v<GitHub run number>
vigneshsivasubramaniyan/vignesh-portfolio:<commit SHA>
vigneshsivasubramaniyan/vignesh-portfolio:latest
```

For example, pull the latest published image with:

```sh
docker pull vigneshsivasubramaniyan/vignesh-portfolio:latest
```

### Local Docker usage

Build and run the site locally:

```sh
docker build -t vignesh-portfolio .
docker run --rm -p 8080:80 vignesh-portfolio
```

Open `http://localhost:8080`.
