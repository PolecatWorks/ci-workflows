# `polecatworks/ci-workflows`

Centralized GitHub Actions reusable workflows (`workflow_call`) for all `polecatworks` DataAgent repositories.

---

## Artifact Lifecycle: PR → Merge Queue → Main → Release

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant PR as Pull Request
    participant MQ as Merge Queue (merge_group)
    participant GHCR as GHCR (Images & Helm)
    participant K8s as Dev Cluster (data-agent-dev)
    participant Main as main Branch / Tag

    Dev->>PR: Open PR
    PR->>PR: pr-push.yaml (rust-pr-push / node-pr-push / helm-pr-push)
    PR->>PR: merge_group.yaml (skips build/integration on PR, reports tests-complete)
    Dev->>MQ: Add PR to Merge Queue
    MQ->>MQ: pr-push.yaml (runs unit/lint checks)
    MQ->>GHCR: docker-merge_group.yaml (runs tests in Dockerfile,<br/>builds amd64+arm64, pushes :sha-CONTENT_SHA)
    MQ->>GHCR: helm-merge_group.yaml (pushes -main-timestamp-sha OCI chart)
    MQ->>K8s: integration-test-merge_group.yaml (Garden + Robot Framework<br/>in ephemeral pr-N namespace, deploys gh-pages, comments PR via REST API)
    MQ->>Main: Merge to main
    Main->>GHCR: docker-merge_branch.yaml (retags :sha-CONTENT_SHA -> :main, :latest)
    Main->>K8s: docker-merge_branch.yaml (rollout-dev: setup-kubectl + rollout restart)
    Main->>Main: fluxcd-merge_branch.yaml (updates FluxCD manifests)
    Dev->>Main: Push SemVer tag (e.g. 1.2.3)
    Main->>GHCR: docker-release.yml (retags :sha-CONTENT_SHA -> :1.2.3)
    Main->>GHCR: helm-release.yml (pushes :1.2.3 OCI chart)
```

---

## How to Use Each Workflow

All callers reference `polecatworks/ci-workflows/.github/workflows/<workflow>.yml@main` and pass `secrets: inherit` when GHCR/GitHub token access is needed.

### 1. `rust-ci.yml` & `node-ci.yml` (PR Unit + Lint)
- **What `rust-ci.yml` does**: Checks out the repo, installs stable Rust (`rustfmt`, `clippy`) with `Swatinem/rust-cache@v2`, optionally spins up a Postgres/pgvector service container with `DATABASE_URL`, and runs `cargo fmt --check`, `cargo clippy --all-targets --all-features -- -D warnings`, and `cargo test`.
- **What `node-ci.yml` does**: Sets up Node (default `22`) with npm caching, runs `npm ci`, executes `test_command` (default `npm test`), and runs `build_command` (default `npm run build`).
- **How to use**: Call from `.github/workflows/ci.yml` on `pull_request` (typically paired with `dorny/paths-filter@v3`):

```yaml
jobs:
  backend-test:
    uses: polecatworks/ci-workflows/.github/workflows/rust-ci.yml@main
    with:
      working_dir: graphrag-container
      postgres_image: pgvector/pgvector:pg18 # optional
      postgres_db: graphrag_test           # optional

  frontend-test:
    uses: polecatworks/ci-workflows/.github/workflows/node-ci.yml@main
    with:
      working_dir: aad-fe-container
      test_command: "npm run test -- --watch=false --browsers=ChromeHeadless"
```

### 2. `docker-merge_group.yaml` (Merge Queue Build & `main` Rollout)
- **What it does**:
  1. `check-image`: Computes `CONTENT_SHA` from `git log -1 --format=%H -- <component_dir>` and inspects GHCR for `:sha-<CONTENT_SHA>`.
  2. `build` (skipped if image exists): Builds `linux/amd64` and `linux/arm64` in parallel (running tests inside the `Dockerfile`) and pushes by digest.
  3. `merge` / `retag`: Creates the multi-arch manifest `:sha-<CONTENT_SHA>`, and on `push` to `main` also tags `:main` and `:latest`.
  4. `rollout-dev` (on `main` if `deployment_name` is set): Runs `kubectl rollout restart` on `polecatworks-runner`.
  5. `docs` (optional, on `main` if `publish_rust_docs: true`): Builds `cargo doc --no-deps` and deploys to `gh-pages` (`docs/rust`).
- **How to use**: Call from `.github/workflows/*-docker-merge_group.yaml` on `merge_group`, `push` (`main`), and `workflow_dispatch`:

```yaml
jobs:
  docker:
    uses: polecatworks/ci-workflows/.github/workflows/docker-merge_group.yaml@main
    with:
      component_dir: graphrag-container
      image_name: ghcr.io/polecatworks/graphrag
      deployment_name: graphrag        # optional: triggers rollout-dev on main
      namespace: data-agent-dev        # optional (default: data-agent-dev)
      publish_rust_docs: false         # optional: publishes cargo doc to gh-pages
    secrets: inherit
```

### 3. `docker-release.yml` (SemVer Docker Release)
- **What it does**: Validates that the pushed git tag matches `X.Y.Z`, computes `CONTENT_SHA` for `component_dir`, verifies `:sha-<CONTENT_SHA>` exists in GHCR, and retags it to `:<tag>` using `docker buildx imagetools create` without rebuilding.
- **How to use**: Call from `.github/workflows/*-release.yml` on `push` tags `*.*.*` with component `paths:`:

```yaml
jobs:
  release:
    uses: polecatworks/ci-workflows/.github/workflows/docker-release.yml@main
    with:
      component_dir: graphrag-container
      image_name: ghcr.io/polecatworks/graphrag
    secrets: inherit
```

### 4. `helm-ci-pr.yml`, `helm-merge_group.yaml`, & `helm-release.yml`
- **What `helm-ci-pr.yml` does**: Runs `helm lint` on `chart_path`.
- **What `helm-merge_group.yaml` does**: Lints the chart, appends `-main-<YYYYMMDDHHMMSS>-<short_sha>` to `Chart.yaml` `version`, and pushes to `oci://ghcr.io/<owner>/<repo>/helm`.
- **What `helm-release.yml` does**: Validates SemVer `X.Y.Z`, sets `Chart.yaml` `version` to `<tag>`, lints, and pushes to `oci://ghcr.io/<owner>/<repo>/helm`.
- **How to use**: Call from `helm-ci-pr.yaml` (`pull_request`), `helm-ci-main.yaml` (`push` to `main`), and `helm-release.yml` (`push` tags `*.*.*`):

```yaml
jobs:
  helm:
    uses: polecatworks/ci-workflows/.github/workflows/helm-merge_group.yaml@main # or helm-ci-pr.yml / helm-release.yml
    with:
      chart_path: charts/graphrag
    secrets: inherit # required for helm-merge_group.yaml and helm-release.yml
```

### 5. `prune-dev-packages.yml` (GHCR Retention)
- **What it does**: Runs a matrix over `packages_json` using `snok/container-retention-policy@v3.1.0` to delete GHCR container versions older than `cut_off` (default `2 weeks ago`), keeping at least 1, skipping `main,latest,*.*.*,v*.*.*`, and preserving the `linux/amd64` and `linux/arm64` child digest manifests referenced by those kept tags.
- **How to use**: Call from `.github/workflows/prune-dev-packages.yml` on `schedule` (`0 0 * * *`):

```yaml
jobs:
  cleanup:
    uses: polecatworks/ci-workflows/.github/workflows/prune-dev-packages.yml@main
    with:
      packages_json: '["graphrag","graphrag/helm/graphrag"]'
    secrets: inherit
```

- Uses `snok/container-retention-policy@v3.1.0` with `skip-tags: main,latest,*.*.*,v*.*.*`, `keep-at-least: 1`, and `cut-off: 2 weeks ago`.
- Preserves `main`, `latest`, SemVer release tags, and the underlying `linux/amd64` and `linux/arm64` child digest manifests referenced by those tags.

### 6. `prune-gh-pages.yml` (Integration Report Pruning)
- **What it does**: Checks out the `gh-pages` branch, sorts `pr/*` directories by most recent commit timestamp, deletes any beyond the `keep_count` (default `10`) most recent directories, and commits/pushes the cleanup.
- **How to use**: Call from `.github/workflows/prune-gh-pages.yml` on `schedule` (`0 0 * * *`):

```yaml
jobs:
  prune:
    uses: polecatworks/ci-workflows/.github/workflows/prune-gh-pages.yml@main
    with:
      keep_count: 10
    secrets: inherit
```


## Workflow Patterns & Operational Gotchas

### 1. PR vs. Merge Queue Split
- **PR (`pull_request`)**: Runs fast lint and unit/DB tests only (`backend-test`, `frontend-test`, `helm-test`).
- **Merge Queue (`merge_group`)**: Builds Docker & Helm artifacts (including in-Docker tests) and runs Garden integration tests.

### 2. Helm OCI Push
- Use `helm package` + `helm push` directly after `helm registry login ghcr.io` instead of `bsord/helm-push@v4`.
- Always lowercase `${{ github.repository }}` before constructing `oci://ghcr.io/<owner>/<repo>/helm` (OCI rejects uppercase characters like `PolecatWorks`).

### 3. Docker Buildx GHA Cache
- Always pair `cache-from: type=gha,scope=<image>-<arch>` with `cache-to: type=gha,scope=<image>-<arch>,mode=max`; otherwise the cache is never populated.

### 4. Self-Hosted `polecatworks-runner` Integration Tests
- `polecatworks-runner` is minimal and does not pre-install `garden`, `kubectl`, or `helm`. Install them in the job (`azure/setup-kubectl@v4`, `azure/setup-helm@v4`, and Garden tarball) and configure the in-cluster `kubeconfig`.
- Pass `PR_NUMBER`, `GARDEN_KUBECONTEXT=local`, `GHCR_TOKEN=${{ secrets.GITHUB_TOKEN }}`, and `GHCR_USER=${{ github.actor }}` to `garden test` so `ghcr-external-secret` populates `ghcr-secret` with valid pull credentials.

### 5. Branch Rulesets & Required Status Checks
- Required status checks from GitHub Actions workflows must have their source set to **GitHub Actions** (not **GitHub Merge Queue**); otherwise PRs are marked `BLOCKED` before they can enter the merge queue.
