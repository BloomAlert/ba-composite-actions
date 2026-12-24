# Service reusable workflow

`.github/workflows/service-cloudrun.yaml` is CI/CD for the Python Cloud Run services (ba-infra#47).

| event | runs |
|---|---|
| `pull_request` | `test` (ruff check, ruff format --check, pyrefly check if configured, pytest; all blocking), then `build` without push |
| `push` / `workflow_dispatch` on `staging` or `prod` | `test` → `build` (push `:<github.sha>`) → `deploy` |

- Auth is WIF only: org secrets `GCP_WORKLOAD_IDENTITY_PROVIDER`, `GCP_ARTIFACT_REGISTRY_READER_SA` (test, and build on `pull_request`; read-only on bloompy), `GCP_ARTIFACT_REGISTRY_WRITER_SA` (build on push) and `GCP_DEPLOY_SERVICE_ACCOUNT` (deploy). No JSON key. `GCP_ARTIFACT_REGISTRY_READER_SA` is required since v2.4.0 (ba-infra#86): a caller that lists its secrets (instead of `inherit`) must pass it. `test` always uses it and `build` uses it on `pull_request`; neither falls back to the writer SA, so the workflow never asks for the deploy SA on a PR. This is only step 1 of ba-infra#86, see Known gaps. The secret exists in both the org Actions and the org Dependabot stores (Dependabot's, added 2026-12-24, is the read-only `dependabot-bloompy-reader@`, which the Dependabot `GCP_ARTIFACT_REGISTRY_WRITER_SA` also holds, so Dependabot PRs authenticate read-only).
- bloompy: the test job uses keyring with the WIF credentials. The build passes the WIF credentials file as the BuildKit secret `gar_service_account`, so existing Dockerfiles that `cp /run/secrets/gar_service_account` work unchanged.
- `test` first fails if any `uv.lock` containing bloompy does not take it from `https://us-west2-python.pkg.dev/ba-basic/bloompy/simple/` with sha256 hashes, or its `pyproject.toml` lacks `[tool.uv.sources] bloompy = { index = "private-registry" }` (PyPI has an unrelated `bloompy`; dependency-confusion guard).
- The AR repo, the image and the Cloud Run service are all named `<repo>-<environment>`.
- `${NAME}` in `cloudrun-flags` / `cloudrun-env-vars` resolves from the environment's GitHub vars, because a caller job cannot read environment vars. A name with no var fails the deploy before it starts.
- `deploy` runs one at a time per repo and environment. Each job has a timeout, and every action is pinned by SHA.
- **No silent rollback (#40):** `deploy` fails when `github.sha` is an ancestor of the commit the live revision runs (its image tag; GitHub compare status `behind`), so re-running an older run can't roll the service back. Rewritten history or a failed compare only warns. A new service, the same commit or an image not tagged with a commit deploys as usual. To roll back, push a revert commit. The deploy SA needs `run.services.list` (in `roles/run.developer`).
- `ruff check` and `ruff format --check` always run and fail the job. `uv run --frozen pyrefly check` runs and fails the job when `pyproject.toml` mentions `pyrefly`, otherwise it is skipped; add it to the repo's dev group and commit `uv.lock` to opt in, with zero errors first (prefer fixing over `# pyrefly: ignore`). Pyrefly is a type checker only; ruff is the linter/formatter.
- The check to require in a ruleset is `<caller job id> / test` (for example `cicd / test`).

## Caller

```yaml
on:
  pull_request:
    branches: [staging, prod]
  push:
    branches: [staging, prod]
  workflow_dispatch: # deploys the branch it runs on

permissions: {}

jobs:
  cicd:
    uses: BloomAlert/ba-composite-actions/.github/workflows/service-cloudrun.yaml@<sha> # vX.Y.Z
    permissions:
      contents: read
      id-token: write
    secrets: inherit
    with:
      environment: ${{ github.base_ref || github.ref_name }}
      # test-database-url: postgresql+asyncpg://postgres:test@localhost:5432/postgres
      cloudrun-flags: |
        --service-account=${GCP_SERVICE_ACCOUNT_EMAIL}
        --min-instances=${MIN_INSTANCES}
      cloudrun-env-vars: |
        ENVIRONMENT=${{ github.ref_name }}
```

Tests run with no app env file or secrets. A repo whose config needs values at import gives them offline defaults in `conftest.py`.

## Known gaps

- PR jobs still have `id-token: write`, and `cicd-github-actions@` trusts any job of a bound repo (repo-scoped WIF binding, no ref condition). So PR code or a malicious dependency can still mint an OIDC token and impersonate the deploy SA. Closing that needs the ref-scoped binding and cutover (ba-infra#86 steps 2-4).
- Dependabot uv updates fail with 401 on the bloompy index (design below, not built).

### Design: Dependabot uv updates with bloompy

1. Land ba-infra#39 first (requires-python range).
2. Add a `registries:` entry in each service's `dependabot.yml` and list it under the uv update:
   ```yaml
   registries:
     bloompy:
       type: python-index
       url: https://us-west2-python.pkg.dev/ba-basic/bloompy/simple/
       username: _json_key_base64
       password: ${{ secrets.BLOOMPY_READER_KEY_B64 }}
   updates:
     - package-ecosystem: uv
       registries: [bloompy]
   ```
3. Credential: if Dependabot supports OIDC for Google Artifact Registry, use that. Otherwise create a dedicated SA that has only `roles/artifactregistry.reader` on the `bloompy` repository, and store its key as one org Dependabot secret. It is the only key allowed, it is read-only on one repository, and it is rotated yearly. Never use `cicd-github-actions@`.
4. Keep `ignore: bloompy` until bloompy has semver releases.
