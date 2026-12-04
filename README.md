# ci-templates

Shared CI/CD pipeline used by all my app repos to test, scan and publish Docker images for deployment.

| Path | Purpose |
| --- | --- |
| `.github/workflows/docker-ci.yml` | Reusable workflow that every app repo calls |
| `starters/ci.yml` | Template for each app repo, so its tests run |
| `starters/compose.yaml` | Template for deploying an app on the VM |

## What the pipeline does

1. Runs the app's `test-command`.
2. Builds the Docker image.
3. Scans it with Trivy and fails on HIGH or CRITICAL vulnerabilities that have a fix available.
4. On `main`, pushes the image to `ghcr.io/<owner>/<repo>`, tagged `latest` and with the commit SHA.

Pull requests run steps 1 to 3 only. The pipeline publishes the image and does not touch the VM. The VM pulls new images by itself: a timer there checks every 5 minutes and restarts any app whose image changed (see "Deployment").

App repos call the workflow at `@main`, so **a change here affects every repo on its next run**.

## Add a new app

### 1. CI, in the app repo

Copy `starters/ci.yml` to `.github/workflows/ci.yml`.

The app repo needs:

- A `Dockerfile` at its root that builds with no build arguments, runs as a non-root user, and listens on one port above 1024. Pin the base image to a version tag, not `latest`.
- A lowercase `owner/repo` name, because it becomes the image name.
- A `test-command` that installs whatever it needs first. It runs directly on a fresh `ubuntu-latest` runner, not inside the image.
- No secrets in the repo or the image.

This repo must be public, or private with Actions sharing enabled.

After the first successful run on `main`, set the package to **Public** (Package settings > Change visibility) so the VM can pull it without credentials.

If the Trivy scan fails, fix the cause: add `apk upgrade` or `apt-get upgrade` to the Dockerfile, or use a newer base image tag. Only as a last resort, ignore a specific CVE in a `.trivyignore` file with a comment and a removal date.

### 2. Deployment, on the VM

Create the shared network (once per VM):

```sh
sudo docker network create web
```

Create the app's folder at `/opt/apps/<app>/`, copy `starters/compose.yaml` into it, edit it, then start it once:

```sh
cd /opt/apps/<app>
sudo docker compose up -d
```

From then on the VM's update timer pulls new images for every folder under `/opt/apps/` automatically. Changes to `compose.yaml` itself are not automatic: edit the file on the VM and run `sudo docker compose up -d` again.

Keep the folder name, service name and (if set) project name the same.

The template publishes no ports. Apps are reached over the `web` network through the shared Cloudflare tunnel: add a public hostname `<sub>.<domain>` pointing to `http://<service-name>:<port>`, where the port is the one the app listens on.

Keep runtime secrets in a `.env` file next to `compose.yaml` (permissions 600), never in the repo or image. Pin third-party apps to a commit SHA tag instead of `latest`. Never run containers privileged and never mount the Docker socket or host paths.

## What to change per app

### `compose.yaml`

| Setting | Template value | What to set |
| --- | --- | --- |
| `name:` (top level) | not in the template, add it | Unique project name for each app on the VM |
| Service name | `myapp` | App name, unique on the `web` network |
| `image` | `ghcr.io/<repo_owner>/<repo>:latest` | The app's image |
| `read_only` | `true` | Relax only if the app must write files |
| `tmpfs` | `[/tmp]` | Paths the app writes temporary files to (e.g. `/var/run`) |
| `mem_limit` | `128m` | Size to the app's needs |
| `cpus` | `0.5` | Size to the app's needs |
| `pids_limit` | `100` | Raise only if the app needs more processes |

Keep as is: `restart`, `cap_drop`, `security_opt` and `networks` (the `web` network is `external: true`).

### `ci.yml`

| Setting | Template value | What to set |
| --- | --- | --- |
| `test-command` | `"<test commands>"` | The app's test and lint commands, in quotes |

Everything else stays as is.
