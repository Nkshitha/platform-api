# platform-api

A small Flask service used to demonstrate a complete delivery path: tests, a hardened
container, security scanning, keyless publishing to AWS ECR, and deployment to Kubernetes.
Its infrastructure lives in the companion repo
[platform-infra](https://github.com/Nkshitha/platform-infra).

## Pipeline (GitHub Actions)

    push to main
         |
       test ----> build ----> security ----+----> push_ecr  (AWS via OIDC, no stored keys)
     (pytest)   (Docker +     (Trivy)      |
                 health check)             +----> deploy     (throwaway kind cluster on the runner)

| Job | What it does |
|---|---|
| test | installs dependencies and runs the pytest suite (8 tests) |
| build | builds the multi-stage image with layer caching, runs it and curls /health and /ready |
| security | Trivy scan for CRITICAL/HIGH vulnerabilities (report-only today; set exit-code to 1 to gate) |
| push_ecr | assumes an AWS role through GitHub OIDC and pushes the image tagged with the git SHA and latest |
| deploy | creates a kind cluster on the runner, loads the image, applies the manifests, waits for rollout |

The kind cluster in CI is created fresh on the runner and discarded. It is independent of any
local cluster.

## Endpoints

| Path | Purpose |
|---|---|
| / | service name, version, environment, hostname |
| /health | liveness check |
| /ready | readiness check |
| /metrics | basic metrics (Prometheus format is planned, see roadmap) |

## Layout

    app/             Flask application and requirements
    tests/           pytest suite
    k8s/             namespace, configmap, deployment, service
    Dockerfile       multi-stage build, non-root user
    .github/         workflows and Dependabot configuration

## Run it locally

    pip install flask pytest
    python -m pytest tests/ -v

    docker build -t platform-api:latest .
    docker run --rm -p 5000:5000 platform-api:latest
    curl localhost:5000/health

    kind create cluster --name platform
    kind load docker-image platform-api:latest --name platform
    kubectl apply -f k8s/
    kubectl get pods -n platform

`kind load` is needed because the deployment uses imagePullPolicy: Never, and a kind node
has its own image store that cannot see Docker Desktop's images.

## Security measures

- Multi-stage image: build tooling is not shipped in the final layer
- Container runs as a non-root user (runAsNonRoot, fixed UID)
- allowPrivilegeEscalation disabled and all Linux capabilities dropped
- CI authenticates to AWS with short-lived OIDC credentials, never static keys
- Third-party actions are pinned to commit SHAs; Dependabot keeps them updated

## Design notes and lessons

- Probes: /ready gates traffic, /health restarts a stuck container. They are separate on purpose.
- Rolling updates use maxUnavailable 0 and maxSurge 1 so capacity never drops during a deploy.
- A CrashLoopBackOff appeared while the root filesystem was read-only. The deployment now
  mounts an emptyDir at /tmp and leaves the root filesystem writable; the next improvement
  is to confirm the exact write with the container logs and restore read-only.
- A test caught a missing parenthesis on utcnow() before it could reach the deploy stage.

## Local and CI versus production

| Here | Production |
|---|---|
| kind, NodePort, imagePullPolicy Never | EKS/GKE, Ingress with TLS, images pulled from a registry |
| kubectl apply from CI | GitOps: Argo CD syncs from Git (Project 4) |
| ConfigMap only | Secrets Manager or Vault with External Secrets |
| no dashboards | Prometheus and Grafana (Project 3) |

## Roadmap

1. Prometheus-format metrics, dashboards and alerts
2. Helm chart and Argo CD for GitOps deployment
