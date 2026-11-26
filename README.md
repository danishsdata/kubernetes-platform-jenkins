# kubernetes-platform-jenkins

Deployment and service manifests for a small service, a Jenkins
pipeline that validates the manifests and deploys them, and a short
runbook for the failures that come up most.

## What's in it

- `k8s/deployment.yaml` — Deployment with 2 replicas, CPU/memory
  requests and limits, and a readiness probe on `/health`.
- `k8s/service.yaml` — ClusterIP Service, port 80 to the container's
  8080.
- `Jenkinsfile` — checkout, dry-run validation of the manifests,
  apply, then a rollout status check.
- `runbook.md` — pods not starting, rollout stuck, service not
  reachable, database connection errors.

The deployment image is a placeholder (`<REGISTRY>/app:<TAG>`):
replace it with a real image before applying. This repo holds the
platform manifests and the pipeline, not the application itself — there
is no app source, Dockerfile, or test suite here, so the pipeline
validates and deploys instead of building and testing.

Portfolio implementation of patterns I use as a DevOps / platform
engineer.

## Run

```
kubectl apply -f k8s/
```

Point Jenkins at this repo and it runs the Jenkinsfile on every push:
checkout, manifest validation, apply, then a rollout status check.
