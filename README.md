# Container Manager

Repository containing Dockerfiles and a GitHub Actions workflow for building and publishing container images to GitHub Container Registry (GHCR).

## Publishing images

The `.github/workflows/build-and-publish.yml` workflow runs when a Git tag is published. For each matrix entry, it:

1. Checks out the repository and, if configured, downloads only the specified requirements file from the source repository.
2. Builds the image using the specified Dockerfile.
3. Publishes the image to `ghcr.io/<owner>/<image>` with the Git tag and also updates `latest`.

To publish a version, create and push a tag:

```shell
git tag v1.0.0
git push origin v1.0.0
```

The workflow requires `packages: write` permission and uses the `GITHUB_TOKEN` provided by GitHub Actions to authenticate with GHCR.

## Adding an image to the matrix

Add an entry under `jobs.docker.strategy.matrix.include` in `.github/workflows/build-and-publish.yml`:

```yaml
include:
  - image: image-name
    dockerfile: docker/name.Dockerfile
    requirements_repository: owner/repository
    requirements_ref: <commit SHA>
    requirements_path: requirements-lock.txt
    requirements_file: dependencies/requirements-lock.txt
```

Checking out dependencies is optional. If `requirements_repository` is not specified, the workflow skips the additional checkout and the Dockerfile uses `requirements.txt` from the repository's build context. If the checkout is configured, `requirements_file` must specify the downloaded file's path relative to the build context.
To make dependencies reproducible, set `requirements_ref` to the SHA of a commit that pins exact package versions (`==`), rather than a moving branch such as `main`.

The Python Dockerfile at `docker/python314.Dockerfile` uses the `REQUIREMENTS_FILE` argument to select the file to install; the default is `requirements.txt`. It includes GPG (GNU Privacy Guard), Doxygen, and Graphviz, installs binary Python packages only, runs the container as a non-root user, and includes Python and its dependencies but not the application code. For an image that does not use Python requirements, use or add an appropriate Dockerfile and configure the corresponding matrix parameters.

## Current image

- Name: `ai-decisional-tree-container`
- Dockerfile: `docker/python314.Dockerfile`
- Dependencies: `requirements-lock.txt` from `alberto-finazzi95/AI-Decisional-Tree` at commit `9b30045e205bd03b52b87676a411f8df787534bb`
- Registry: `ghcr.io/<owner>/ai-decisional-tree-container`
