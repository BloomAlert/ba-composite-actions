# BloomAlert Composite Actions 

This repo contains the following structure:

```
.github/workflows/   # reusable workflows (WIF auth): service-cloudrun, etl-*
```

The key-based composite actions (build-docker, build-podman, deploy-cloudrun, python-test) were removed; use the reusable workflows. They remain available at tags <= v2.0.0.

## Service reusable workflow

`.github/workflows/service-cloudrun.yaml` is test → build → deploy for the Python Cloud Run services, with WIF auth; see [docs/service-cloudrun.md](docs/service-cloudrun.md).

## ETL reusable workflows

`.github/workflows/etl-build.yaml`, `etl-deploy.yaml` and `etl-conformance.yaml` are for the `etl-*` fleet; see [docs/etl-workflows.md](docs/etl-workflows.md).
