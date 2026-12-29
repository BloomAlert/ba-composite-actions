# ETL reusable workflows

`etl-build.yaml` and `etl-deploy.yaml` build and run the `etl-*` fleet's Cloud Run jobs (etl-template #47 CI, #50 RUN, #52 ALERT). `etl-conformance.yaml` checks a repo against the ETL standard (CI-06).

- Pin both workflows by full SHA with a `# vX.Y.Z` comment (CI-04/05).
- Examples are in [`examples/`](examples/):
  - ews: in-place adoption
  - stormglass: collapses 11 instances
  - cmems maps: two resource tiers plus `next`
- This repo is public, so nothing environment-specific lives in it.
- bloompy (Artifact Registry) can be installed at build time: see [bloompy at build time](#bloompy-at-build-time).

## Inputs

| | `etl-build` | `etl-deploy` |
|---|---|---|
| `environment` (required) | `staging`/`prod`, must equal `github.ref_name` | same for `mode: deploy`; any branch for `mode: drift` |
| `declaration` | default `deploy/runtime.yaml` | same |
| `mode` | – | `deploy` (default) or `drift` |
| `dry_run` | – | `true` prints the plan and the orphans and executes nothing |
| outputs | `image` (`…:<sha>`), `digest` | – |

Callers pass `secrets: inherit`. Each name below is looked up in vars, then in secrets.

| name | used by |
|---|---|
| `GCP_PROJECT_ID`, `GCP_REGION` | all (repo- or org-level vars) |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | all (WIF only) |
| `GCP_ARTIFACT_REGISTRY_WRITER_SA` | build |
| `GCP_DEPLOY_SERVICE_ACCOUNT`, `GCP_WORKFLOW_SERVICE_ACCOUNT`, `GCP_SCHEDULER_SERVICE_ACCOUNT` | deploy |
| `GCP_DRIFT_SERVICE_ACCOUNT` | drift: a **read-only** SA |
| `ETL_OPS_NOTIFY_URL` | deploy: the env's ba-ops-notify URL, set as the Workflow's `NOTIFY_URL` |
| `ETL_ALERT_CHANNEL` | deploy: the notification channel of `#etl-errors-<env>` (`projects/…/notificationChannels/…`) |
| the declaration's `job.service_account_var` | deploy |
| the declaration's `env` names | deploy: **vars only** (below) |

**Jobs and environments:**
- **Deploy** runs with `environment: <env>`, so environment-level values resolve.
- **Drift** has no environment, uses only repo/org vars and the drift SA, and never writes.

**Hardening:**
- **Permissions:** the calling job grants `contents: read` and `id-token: write`, and nothing else.
- **Concurrency:** `deploy-<env>-<declaration>` (CI-03), keyed per flow.
- **No silent rollback:** Apply aborts unless the env branch head equals `github.sha`, so re-running an old commit can't overwrite a newer deploy.
- **No values in output:** `render.py` writes values to files in `$ETL_OUT`, which are never printed:
  - `job-env.yaml` and `workflow-env.yaml`, passed with `--env-vars-file`
  - `heartbeat-policy.json`
  - `secrets.env`
  
  The plan holds names, flags and `"$S_<NAME>"` references only, in dry runs too.

## bloompy at build time

`etl-build` passes its WIF credentials file (short-lived, no JSON key) as the BuildKit secret `gar_service_account`, the same name `service-cloudrun` uses. A Dockerfile that doesn't mount it ignores it, so nothing changes for repos without bloompy. The build SA (`GCP_ARTIFACT_REGISTRY_WRITER_SA`) needs `roles/artifactregistry.reader` on the `bloompy` repository (IAM table below).

`pyproject.toml` (the same block as ba-ms-template):

```toml
[tool.uv]
keyring-provider = "subprocess"
exclude-newer = "7 days"
# Artifact Registry serves no upload date, so the 7-day window (PKG-10) would drop
# every bloompy version. bloompy is ours (released by its CODEOWNER): exempt it.
exclude-newer-package = { bloompy = false }

[[tool.uv.index]]
name = "private-registry"
url = "https://oauth2accesstoken@us-west2-python.pkg.dev/ba-basic/bloompy/simple/"
# Only bloompy is looked up here. Without this, uv asks GAR for every package first.
explicit = true

[tool.uv.sources]
# PyPI has an unrelated "bloompy" (dependency confusion): always take it from GAR.
bloompy = { index = "private-registry" }
```

Dockerfile builder stage, replacing the plain `uv sync`:

```dockerfile
# bloompy comes from Artifact Registry through keyring (pyproject [tool.uv]).
RUN uv tool install keyring==25.7.0 --with keyrings.google-artifactregistry-auth==1.1.2

# The GAR credentials exist only during this RUN (a secret mount, never a layer).
RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=secret,id=gar_service_account,required=true \
    GOOGLE_APPLICATION_CREDENTIALS=/run/secrets/gar_service_account PATH="/root/.local/bin:$PATH" \
    uv sync --locked --no-dev --no-install-project
```

- Repeat this in every Dockerfile of the repo that installs bloompy.
- Locally: `uv tool install keyring --with keyrings.google-artifactregistry-auth` and `gcloud auth application-default login`, then `uv lock` as usual; for `docker build`, add `--secret id=gar_service_account,src=$HOME/.config/gcloud/application_default_credentials.json`.
- Not covered here: the repo's PR checks and Dependabot also need GAR access (an auth step for tests, a `registries:` block in `dependabot.yml`, see [service-cloudrun.md](service-cloudrun.md)).

## Declaration (RUN-03)

One file per flow (one job, one Workflow). Flows may share an image, e.g. CPU/memory tiers such as `maps` and `maps-large`.

```yaml
flow: maps-large              # optional; part of the RUN-02 default name
name: …                       # optional base name, default RUN-02 (below); job = <name>-<env>
workflow_name: …              # optional, default <name>;               workflow = <workflow_name>-<env>
scheduler_name: …             # optional, default "<name>-{instance}"; scheduler = <scheduler_name>-<env>
dockerfile: Dockerfile.maps
image: map                    # AR image name and buildx cache scope
job:
  service_account_var: GCP_MAP_JOB_SERVICE_ACCOUNT_EMAIL
  cpu: 2
  memory: 8Gi
  timeout: 1200s              # Ns/Nm/Nh; the Workflow waits timeout + 600s for jobs.run
env:                          # each value is looked up in vars ONLY (never GitHub secrets)
  - AUTH0_DOMAIN              # NAME           = var NAME
  - GCP_BUCKET_NAME=GCP_MAPS_BUCKET   # NAME=SOURCE
  - SFTP_BANNER_TIMEOUT?      # optional: unset -> omitted (otherwise the deploy fails)
  - AUTH0_CLIENT_SECRET_KEY   # pointer: the var holds a Secret Manager secret NAME (APP-03)
secrets:                      # optional: ENV_NAME: <existing Secret Manager secret>[:<version>], default latest
  SLACK_BOT_TOKEN: slack-bot-token-{env}   # {env} substituted
time_zone: America/Santiago   # required here or per instance
retry: {count: 16, backoff_seconds: 1800}   # optional
next: etl-ingestion-cmems-timeseries        # optional: Workflow (minus -<env>) started on success, same input
heartbeat_window: 25h         # optional, 1h..25h; required when it can't be derived (below)
heartbeat: false              # optional opt-out
replaces:                     # optional RUN-04: old resources the flow as a whole supersedes ({env} substituted)
  - etl-map-ingestion-legacy-{env}
instances:                    # one Scheduler each; name = [a-z0-9-], also the `instance` label; may be []
  - name: chl-02
    schedule: "15 8 * * *"
    args: [--ts-id, CHL-02, --publish-arrival, --source, nrt]
    chain: false              # optional (default true): this instance's runs never start `next`
    replaces:                 # RUN-04: exact old resources this instance supersedes ({env} substituted)
      - etl-map-ingestion-chl-02-{env}
      - workflow-map-ingestion-chl-02-{env}
      - schedule-map-ingestion-chl-02-{env}
```

A flow with `instances: []` gets a job and workflow but no scheduler (and needs no `GCP_SCHEDULER_SERVICE_ACCOUNT`): it's started by `next`, a Cloud Function or by hand. The `instances` key itself is required. It has no schedule to derive a heartbeat from, so it needs `heartbeat_window` or `heartbeat: false`, and its legacy resources go in the flow-level `replaces`. Any existing scheduler that targets its workflow is an orphan and is paused (below).

`ENVIRONMENT` and `GCP_PROJECT_ID` are always set on the job. Each deploy sets the full env (`--env-vars-file` replaces it) and all secret refs (`--set-secrets`, or `--clear-secrets` when none are declared). Container args and command are reset on every deploy (`--args='' --command=''`); the image ENTRYPOINT owns the command (DOCK-06).

### Credentials (Secret Manager only)

A credential's value never goes through GitHub into the job's plain env (readable by anyone with `run.jobs.get`). Two patterns, both on secrets that **already exist** in Secret Manager; `etl-deploy` never creates a secret or copies a value into one:

1. **Pointer (preferred, APP-03; etl-template `docs/standard.md`).** A var `FOO_KEY=<secret-name>` goes in `env`; the app fetches the value at runtime with the Secret Manager client.
2. **`secrets:`** for third-party code that needs the value itself in an env var. `NAME: <secret>[:<version>]` renders `--set-secrets NAME=<secret>:<version|latest>`; Cloud Run resolves it at execution start.

The render **fails** when:
- an `env` name exists only as a GitHub secret (move the name into a var as a pointer, or map it under `secrets:`); this applies to optional `NAME?` entries too
- a `secrets:` secret doesn't exist in the project: `live.sh` runs `gcloud secrets describe` on each (read-only, metadata only)
- a `secrets:` name is also in `env`, or the reference isn't `<secret>[:<n>|latest]`

**IAM (grant it yourself, outside this workflow):**
- the job's runtime SA (`job.service_account_var`) needs `roles/secretmanager.secretAccessor` on each secret it reads, for both patterns
- the deploy SA needs `secretmanager.secrets.get` (e.g. `roles/secretmanager.viewer`) on each `secrets:` secret, for the existence check

## Naming (RUN-02)

- **Repos that collapse per-instance resources** take the defaults:
  - job and workflow: `<repo-short>[-<flow>]-<env>`
  - scheduler: `<repo-short>[-<flow>]-<instance>-<env>`
  - `repo-short` is the repo name without a trailing `-gcp`.
- **Existing single-job repos** declare their current names with `name`, `workflow_name` and `scheduler_name`. Adoption is then an in-place update with no cutover.
- The AR repo is `<repo>-<env>`, unchanged.
- Job and workflow names are capped at 63 characters.

## Execution path (RUN-01, ALERT-01/02)

```
Scheduler (per instance) ── POST …/workflows/<wf>/executions
   {"argument": "{\"args\":[…],\"labels\":{\"instance\":…[,\"flow\":…]}}", "labels": {"instance": …}}
Workflow etl/workflow.yaml (generic, one per flow)
   input not {args?, labels?, chain?, retry?} or wrong types → ba-ops-notify job_failed (execution null), then raise
   for attempt in 1..min(retry ?? RETRY_COUNT, RETRY_COUNT)+1:  jobs.run(JOB_NAME, containerOverrides[0].args = args)
      exit 2 (config) → stop retrying now
      other failure, attempts left → WARNING log (attempt n/max, execution, exit code), sleep RETRY_BACKOFF_SECONDS
   failed → ba-ops-notify job_failed (last attempt's exit code/class, attempt n/max), then raise
   success → ba-ops-notify job_succeeded; then, if NEXT_WORKFLOW and chain, executions.create(same argument, same labels)
```

- **Labels** are native Workflows *execution* labels. Cloud Run's `jobs.run` has no per-execution labels.
- **Events** use ba-ops-notify's typed v2 format: `{schema_version: 2, source: {job_name, gcp_project_id, gcp_region, environment}, event: {...}}`. The `event` has:
  - `event_type`: `job_failed` or `job_succeeded`
  - `severity`: `ERROR` or `INFO`
  - `title`, and `summary`. On failure it is the cause (ALERT-01): the execution's ERROR line logged by etl-template's `src/shared/entrypoint.py` (`jsonPayload.exit_code` set), read from Cloud Logging, traceback dropped, capped at 500 characters. The lookup polls up to 3 times, waiting 5 s before each (log ingestion lag). If it finds nothing or fails (e.g. a repo not on `entrypoint.py` yet, or no `roles/logging.viewer`), the summary is the Cloud Run error message, as before.
  - `log_uri`: the execution's console logs
  - `context`: the instance labels, plus:
    - `exit_code`: on failure, the first task's `lastAttemptResult.exitCode`; `0` on success
    - `exit_class`: APP-05 classes (0 ok, 1 bug, 2 config, 3 transient source, else unknown)
    - `execution`, `attempt`, `args`
  - **Exit 2 is not retried** (D6): a config error can't fix itself, so it alerts after one attempt instead of `RETRY_COUNT` × `RETRY_BACKOFF_SECONDS` later. The code is read from the Cloud Run error message (`… failed with exit code: 2 and message: …`). Exit 1 and anything else still retry until etl-template#47 closes the classification gaps.
  - **One `job_failed` per run** (last attempt only; earlier failures log a WARNING). A run that recovers by retrying sends only `job_succeeded`, so it stays silent in Slack unless a failure thread already exists.
  - Notifying is **fail-soft**: a notifier error is logged and never fails the workflow.
- **Input is validated** before the job runs (#21): it must be a JSON object with only the keys `args` (list of strings), `labels` (object), `chain` (bool) and `retry`. Anything else, e.g. `{"start_dt": …}` or `"args": "--x"`, sends `job_failed` and fails the execution with no job run, instead of silently running the job's default window. All keys are optional: no `--data`, `{}` or no `args` still run the job with its defaults.
- **Manual run:** `gcloud workflows run <wf> --data='{"args":["--start-date","…"],"labels":{"instance":"manual"}}'`
  The instance label goes in `--data`: the workflow reads `labels` from its input (it becomes the notify `context` and the Slack thread key). `--labels` only tags the execution in GCP and never reaches the workflow.
- **Skip `next` for one run:** add `"chain": false` (default `true`), e.g. a maps backfill without the timeseries run:
  `gcloud workflows run <wf> --data='{"args":["--start-date","…"],"chain":false,"labels":{"instance":"manual"}}'`.
  When the next workflow is started, `chain` and `retry` are removed from its input; everything else is passed unchanged.
- **Fewer retries for one run:** add `"retry": n` (integer >= 0) to use at most `n` retries instead of `RETRY_COUNT`, e.g. `"retry": 0` for a manual run that should fail once, not retry 16 times.
  - It can only lower retries: values above `RETRY_COUNT` are clamped to it.
  - Fail-soft: a non-integer or negative value is ignored (`RETRY_COUNT` applies) and logged as a WARNING in the execution's logs.
  - Without `retry`, behavior is unchanged; older workflows ignore it.

## Deploy steps (`dry_run` prints them only)

`etl/live.sh` takes a read-only snapshot of jobs, workflows (with labels and `JOB_NAME`), schedulers, `etl-heartbeat-*` metrics and policies, and which of the declaration's `secrets:` exist. `etl/render.py` turns the declaration plus that snapshot into a bash plan, where each resource is a `create` or an `update`:

0. **No silent rollback (#40):** when the live job runs an image tagged with another commit, the plan first compares it with `github.sha` (GitHub compare) and fails if `github.sha` is an ancestor (`behind`): a re-run of an older run can't roll the flow back. A newer commit that skipped this flow through `paths:` filters deploys fine (this replaces the old "branch HEAD == github.sha" check, which failed those). Rewritten history or a failed compare only warns. To roll back, push a revert commit.
   - `next` names a workflow that doesn't exist yet → `::warning::` (its runs would fail after the job succeeds).
1. `run jobs deploy <job> --image=<image>:<sha> --env-vars-file --set-secrets|--clear-secrets --args='' --command=''` (fails before anything changes if the image wasn't built)
   - then `artifacts docker tags add <image>:<sha> <image>:deployed-<job>` (RUN-05): moves this job's own tag to what it now runs. The tag is per job, so flows sharing an image (cmems `map`, user-tracking `main`) never race on it (a shared tag failed with `ALREADY_EXISTS`) and each live job's digest is kept even when they end on different commits.
2. `workflows deploy <wf> --source=etl/workflow.yaml --env-vars-file --labels=etl-repo=…,etl-declaration=…,etl-env=…`. The labels (set in full, like the env) are the flow's identity across renames (#33); the env is in them because staging and prod share a project. `etl-deploy` checks this repo out at its own commit (OIDC `job_workflow_sha`).
3. **Orphans (RUN-04),** right after the workflow, before the schedulers:
   - What counts as an orphan:
     - everything named in `replaces` (flow-level or per instance)
     - schedulers that target this flow's workflow but aren't declared (removed instances)
     - a workflow with this flow's labels but another name (`name`/`flow`/`workflow_name` renamed without `replaces`, or a revert of a cutover), its `JOB_NAME` job and the schedulers that target it (#33). Only workflows deployed with labels are found, so a flow must deploy once on this version before a rename is caught.
     - the heartbeat metric/policy of every replaced or renamed job, and the flow's own when it sets `heartbeat: false` (they would fire forever)
   - ENABLED orphan schedulers are **paused** before any scheduler is created or updated, so two schedulers never fire, even when a create fails mid-deploy. The cost: a cutover can miss one tick (re-run by hand or wait for the next tick) instead of running twice.
   - All orphans are printed. Nothing is deleted: delete them by hand after prod is verified, then drop the `replaces` entries.
   - The deploy **fails** if a `replaces` name doesn't exist, if a replaced scheduler targets a workflow this flow neither owns nor replaces, or if a `replaces` name is also declared by the flow (in-place adoption needs no `replaces`). That keeps flows independent of deploy order.
4. `scheduler jobs create|update http`, once per instance. A declared scheduler that is live and `PAUSED` stays paused (deploys never resume, the pause may be on purpose) and gets a `::warning::` with the resume command, e.g. after reverting a cutover.
5. **Heartbeat (ALERT-03):**
   - log metric `etl-heartbeat-<job>`: the job's `Container called exit(0).` lines
   - alert policy of the same name, which fires when the sum is < 1 over the window
   - missing data counts as a breach (the ba-infra pattern)
   - it notifies `ETL_ALERT_CHANNEL`
   - **The window:**
     - every N minutes or hours, or hourly: 3× the interval, at least 1h
     - daily: 25h, the alerting maximum
     - no instances, or anything else (day-of-week/month, names, ranges) needs `heartbeat_window` or `heartbeat: false`, otherwise the deploy fails
     - with several instances, the smallest window wins
   - The policy is created in the same run as its metric. A just-created metric can lag, so the create retries (10 tries, 60 s apart: GCP says a new metric can take up to 10 min to show) only on a "metric unknown" error; any other error fails the deploy.
   - A newly created policy is **snoozed for its first window** (`<metric>-first-window`), so a metric with no data yet can't raise a false alarm. A snooze failure (e.g. a missing IAM role) is a `::warning::`, never a failed deploy; the cost is one early incident. Updating an existing policy never snoozes it.

**RUN-05 (Artifact Registry):**
- `etl-build` sets the cleanup policy once, when it creates `<repo>-<env>` ([`etl/ar-cleanup-policy.json`](../etl/ar-cleanup-policy.json)):
  - keep versions whose tag starts with `deployed` (`deployed-<job>`: what `etl-deploy` last deployed to each job)
  - the plain `:deployed` tag from before v1.7.1 no longer moves (and stays kept). Delete it (`gcloud artifacts docker tags delete <image>:deployed`) once the repo is on v1.7.1+ and every flow on that image has redeployed in both envs (each has its `deployed-<job>` tag).
  - keep the 30 most recent versions of each image (~10 single-platform builds: each buildx push is an index + image + provenance attestation)
  - delete all other tagged versions
  - delete untagged versions older than 7 days
  - AR never deletes manifests that a kept image index references.
- Existing repos get it from the one-off `etl/ar_cleanup.py PROJECT REGION live.json [--apply]`.
  - It is a **dry run by default**: it lists, per repo, what the policy would delete.
  - With `--apply` it also adds a Keep rule for every image a live Cloud Run job or service runs.
  - Repos whose policy predates `keep-deployed` need it re-applied (`--apply`); `etl-build` only sets the policy at creation.

Self-check: `python3 etl/test_render.py` (needs `yq`). Proof mode: `python3 etl/test_render.py live.json`.

## Drift check (RUN-06)

`mode: drift` runs on a schedule (see [`examples/ews/drift.yaml`](examples/ews/drift.yaml)). It prints two lists and exits 1 when either is non-empty:

- `MISSING`: declared resources that aren't live, including the heartbeat.
- `UNDECLARED`: orphans that haven't been deleted.

It needs names only, not values.

## Conformance check (CI-06)

`etl-conformance.yaml` runs etl-template's `scripts/conformance.py` against the caller. It uses the template at the tag the caller's `.copier-answers.yml` pins (`_commit`), so a repo is checked against the standard it adopted, and it passes `--template`, so SHARED-02 checks for edits to template-owned files. Fleet repos therefore carry no copy of the script. etl-template itself, which has a `copier.yml`, runs its own script and needs no token.

```yaml
  conformance:
    permissions:
      contents: read
    uses: BloomAlert/ba-composite-actions/.github/workflows/etl-conformance.yaml@<sha> # vX.Y.Z
    with:
      # pr_checks.yaml is template-owned (byte-checked by SHARED-02), so the
      # per-repo switch is a repo variable, not an edit here.
      warn: ${{ vars.ETL_CONFORMANCE_ENFORCE != 'true' }}
    secrets:
      ETL_TEMPLATE_APP_CLIENT_ID: ${{ secrets.ETL_TEMPLATE_APP_CLIENT_ID }}
      ETL_TEMPLATE_APP_PRIVATE_KEY: ${{ secrets.ETL_TEMPLATE_APP_PRIVATE_KEY }}
```

etl-template is private, so the job reads it with a GitHub App token. The App is installed on etl-template only, with Contents: read. Its client ID and private key are org secrets, set in both Actions and Dependabot, because Dependabot PRs only see Dependabot secrets. A missing or untagged `_commit`, or missing secrets, fails the job with a message naming the fix.

## IAM (verify in phase 2)

| SA | roles |
|---|---|
| deploy | `roles/artifactregistry.writer` on `<repo>-<env>` (`tags add` needs `artifactregistry.tags.create`/`.update`), `roles/run.developer`, `roles/workflows.editor`, `roles/cloudscheduler.admin` (pause included), `roles/logging.configWriter`, `roles/monitoring.alertPolicyEditor`, `roles/monitoring.snoozeEditor` (first-window heartbeat snooze), `roles/iam.serviceAccountUser` on the job, workflow and scheduler SAs. Possibly also `roles/monitoring.notificationChannelViewer`, if attaching the channel needs `notificationChannels.get` |
| drift (read-only) | `roles/run.viewer`, `roles/workflows.viewer`, `roles/cloudscheduler.viewer`, `roles/logging.viewer` (metrics list), `roles/monitoring.viewer` |
| workflow | what it has today (`run.jobs.runWithOverrides`, `run.invoker` on ba-ops-notify), plus `roles/run.viewer` (`tasks.list` for the exit code), `roles/workflows.invoker` (`next`) and `roles/logging.viewer` (`logEntries.list` for the cause) |
| build | `roles/artifactregistry.writer`, plus `artifactregistry.repositories.create` and `.update` (set the policy at creation; `repoAdmin` lacks `update`); `roles/artifactregistry.reader` on the `bloompy` repository for repos that install bloompy |
| `ar_cleanup.py` operator | `roles/artifactregistry.reader` + `roles/run.viewer` for the dry run; `roles/artifactregistry.admin` to `--apply` |
