# Upstream

This folder is a copy of [SerpBear](https://github.com/towfiqi/serpbear) (MIT) so Blanchard Portable Buildings can self-host Google rank tracking later. SerpBear’s own `LICENSE` and `README.md` are unchanged.

| | |
| --- | --- |
| Upstream | https://github.com/towfiqi/serpbear |
| Branch imported | `main` |
| Upstream commit | `414ec8e441b1ae794ea7738c9e4c533a7c5e5dbc` |
| Upstream version | 3.1.2 (`package.json`; commit message `chore(release): 3.1.2`, dated 2026-10-30) |
| Import date | Dec 7, 2026 |
| Import method | `git subtree` with full upstream history (not a squashed snapshot, not a fork) |

The import commit’s second parent is that upstream SHA. Later `git log` / `git blame` inside `serpbear/` still reach the original SerpBear commits.

## Pulling upstream updates

From the Blanchard repo root, when you want a newer SerpBear `main`:

```bash
git remote add serpbear https://github.com/towfiqi/serpbear.git   # once per clone
git fetch serpbear
git subtree pull --prefix=serpbear serpbear main
```

Do not pass `--squash`. The original import kept full history, and later pulls need to match that.

If `git subtree pull` reports a conflict, resolve it inside `serpbear/` and commit the merge. Do not move SerpBear’s files out of this folder as part of an update.

## Subfolder notes

**Docker build context.** `Dockerfile` copies `package.json` and the rest of the app from the build context root (`COPY package.json package-lock.json ./` and `COPY . .`). That root is this `serpbear/` directory, not the Blanchard repo root. From the repo root:

```bash
docker build -t serpbear ./serpbear
```

`docker build .` at the repo root will not see `package.json` and will fail. `docker-compose.yml` pulls `towfiqi/serpbear:latest` by default (`build: .` is commented out). If that line is uncommented, run Compose from `serpbear/` so the context stays this folder.

**GitHub Actions.** Upstream’s publish workflow is at `serpbear/.github/workflows/docker-publish.yml`. GitHub only runs workflows in the repository-root `.github/workflows/` directory, so this file does not run here. It also logs into Docker Hub as the upstream image (`towfiqi/serpbear`). Leave it in place; do not copy it to the repo root unless you intend to publish an image.

## Not set up in this import

No deploy, API keys, scraper, Google Search Console, or CI was configured. `serpbear/.env.example` is upstream’s public sample file (placeholder `USER`, `PASSWORD`, `SECRET`, and `APIKEY`). It is not a Blanchard environment. Before any real self-host, generate new values and keep them out of git. Do not commit a `.env` file.
