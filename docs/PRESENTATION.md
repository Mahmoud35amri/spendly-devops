# Presentation plan (~10 minutes + Q&A)

Goal: show that the whole chain works (code → pipeline → image → cluster → observability → security) and explain the decisions behind it. Keep the slides light and spend the time on the demo.

## Before you present

```sh
# 10 minutes before: start everything so nothing downloads on stage
docker compose up -d --build                           # app :3000, Grafana :3001, Prometheus :9090, Jaeger :16686
kind create cluster --config k8s/kind-config.yaml      # skip if the cluster already exists
docker build -t ghcr.io/mahmoud35amri/spendly-devops:latest .
kind load docker-image ghcr.io/mahmoud35amri/spendly-devops:latest --name spendly
kubectl --context kind-spendly apply -k k8s
node scripts/traffic.js http://localhost:3000 600 &    # keeps the dashboard alive
```

Open these tabs: **https://spendly.mahmoudamri.me** (production), the GitHub repo (Issues, Pull requests, Actions), the latest CI run with its *Release* job, Grafana `http://localhost:3001`, Jaeger `http://localhost:16686`, the app `http://localhost:30080`, and the ZAP report from the run artifacts.

## Timeline

| Time | Slide / screen | What to say |
|---|---|---|
| 0:00 | **Title**: Spendly, DevOps end to end | One sentence: an offline-first expense tracker whose sync API I ported to Node, then built, tested, scanned, containerized, deployed and observed automatically. |
| 0:45 | **The app and the API** | PWA on the phone, changes queue offline, `POST /api/sync` pushes and pulls with a cursor, newest edit wins. 149 lines of API code (CI enforces < 150). Ported from Cloudflare Pages Functions because that runtime cannot run in Docker/K8s or expose metrics. |
| 1:45 | **Architecture diagram** (from the README) | Device → Service (NodePort) → pod (Express + SQLite on a PVC) → Jaeger; Prometheus scrapes `/metrics`; Grafana reads Prometheus. |
| 2:30 | **GitHub workflow**: Issues tab, then a PR | One issue per task (#8–#14, #25, #27, #30), one PR per issue with *Closes #n*, CI must be green before merge. Peer review exchange: show the classmate's comments on #26 (health always 200, unbounded import loop, digest and SHA pins), the replies and the fix in #31, then my review of their *taskflow-api* PRs (#13, #17, #18, #21) |
| 3:30 | **Pipeline**: Actions run graph | `Build & test` ∥ `SAST` → `Docker image` → `Deploy to kind` + `DAST` → `Release` (main). Show the job summary: size guard, CodeQL count, ZAP alert list, published image tag, released version. |
| 4:30 | **Demo: Kubernetes** | `kubectl --context kind-spendly -n spendly get pods,svc,pvc`; open the app on `:30080`, add an expense; `kubectl delete pod -l app=spendly` and show the data survives (PVC). |
| 5:30 | **Demo: production** | Open https://spendly.mahmoudamri.me (valid certificate). `curl https://spendly.mahmoudamri.me/api/health`: `version` is the last commit of `main`, released by CI after every check passed. Explain the deploy key's forced command and the namespace-only account. |
| 6:15 | **Demo: observability** | Grafana dashboard (rate, p95, errors, records synced). `docker compose logs app \| tail -3`: copy a `trace_id`, paste it in Jaeger, show the span tree down to `sync.transaction`. |
| 7:30 | **Security** | CodeQL (Security tab, any finding fails the build). ZAP API scan of the deployed service (gate on High). App controls: key checked before parsing, validation, helmet/CSP, rate limit, log allowlist. Pod: restricted, non-root, read-only FS. |
| 8:45 | **Lessons learned** | 3 points from the report: rate limiting vs. probes, a security gate that could not fail, a health check that could not fail (found by the peer review). |
| 9:30 | **What I would do next** | Postgres to scale out, Argo CD (pull-based GitOps) instead of the SSH push, Prometheus Operator + alerts in the cloud cluster, image signing (cosign) and deploying by image digest. |

## Q&A preparation

**Why port the API instead of keeping Cloudflare?**
Workers/Pages Functions run on Cloudflare's own runtime: no container image, no Kubernetes, no Prometheus endpoint. The port keeps the contract (same routes, JSON, status codes), so the PWA and the widget did not change. The SQL is unchanged because D1 is SQLite.

**Why SQLite and only one replica?**
It was the database of the original (D1). One file means one writer, and the PVC is ReadWriteOnce, hence `replicas: 1` and `strategy: Recreate`. Scaling out needs a client-server database (Postgres). The sync SQL is standard upsert, so the move is small.

**How does sync stay consistent?**
In one transaction: reserve n revision numbers (`INSERT … ON CONFLICT … RETURNING rev`), upsert every change with its own revision, but only replace a record if the incoming `updatedAt` is newer (last write wins). Clients pull everything with `rev > cursor`, 1000 at a time.

**How is the sync key protected?**
Only its SHA-256 hash is stored (the vault id). It is checked before the body is parsed. Logs use an allowlist of fields, so the `Authorization` header is never written. A test checks the key format; CORS only allows known origins.

**Difference between liveness and readiness probes? Why different checks?**
Readiness removes the pod from the Service; liveness restarts it. Readiness calls `/api/health`, which queries SQLite and answers 503 when it fails, so a broken database stops traffic. Liveness only checks that the port accepts connections: restarting would not fix a full or corrupted volume, it would just loop. Both used `/api/health` until the peer review pointed out that it answered 200 even when the database check failed (fixed in #31).

**Why pin actions to commit SHAs?**
A tag like `@v5` can be moved to different code by whoever controls the action's repo; that is how the `tj-actions/changed-files` compromise reached thousands of pipelines in 2025. A SHA cannot change. The same goes for the base image (`node:24-alpine@sha256:…`) and the ZAP image. Dependabot opens a weekly PR to move the pins, and that PR runs the whole pipeline. (Raised in the peer review, fixed in #31.)

**Why did you move the rate limit?**
With a NodePort, kube-proxy rewrites the source IP to the node's address, the same address the kubelet probes from. A busy client (or the DAST scan) would push the probes into 429s and the pod would leave the Service. The limiter covers every route but skips `/api/health` and `/metrics`, and a test checks both sides. (CodeQL also flagged the first version, where the PWA file routes had no limit at all.)

**What do the metrics tell you, and why label by route template?**
Request rate, errors and latency (the RED method) per route and status, plus records synced. Labelling by `req.url` would create one time series per id or query string and blow up Prometheus memory; the route template keeps it bounded.

**How do logs and traces connect?**
The OpenTelemetry pino instrumentation adds `trace_id`/`span_id` to every log line. Search the trace id in Jaeger to see the request's spans; the manual `sync.transaction` span shows time spent in SQLite.

**What did CodeQL actually find?**
First, two file routes without a rate limit and a weak `github.io` hostname check. Then the first full scan of `main` found a stored XSS in the PWA: the currency setting syncs to every device and was inserted into `innerHTML`. PR runs had missed it because CodeQL only reports changed lines on pull requests; the pipeline now runs the full analysis everywhere.

**What does SAST find vs DAST?**
SAST (CodeQL) reads the code without running it: injection, path traversal, unsafe regex, missing rate limit… DAST (ZAP) attacks the running service through its OpenAPI spec: missing headers, error leaks, injection by fuzzing. They catch different classes of bugs, which is why the pipeline runs both.

**Why is the pipeline allowed to fail on High DAST alerts only?**
Medium/Low alerts on an HTTP-only local deployment are often informational (e.g. no HTTPS). They are listed in the job summary and reviewed; High risk blocks the merge.

**How do you make sure the cluster runs the tested image?**
The image job saves the exact image it built; the deploy job loads it into kind and pins the kustomization to `sha-<commit>`. On `main` the same tag is pushed to GHCR.

**How is it deployed to the cloud?**
k3s on an Oracle Cloud ARM VM runs the same base manifests plus a `production` overlay: Traefik Ingress, a Let's Encrypt certificate from cert-manager, `TRUST_PROXY=1`. On `main`, after kind and DAST pass, the release job runs `ssh deploy@server <commit>`. That key's forced command only deploys commits of `main`, pins `sha-<commit>` and runs `kubectl apply -k` with an account limited to the `spendly` namespace. CI then checks that `/api/health` reports the new version. Images are multi-arch because the VM is ARM.

**What happened to the data on the old Cloudflare server?**
It moves on its own. The first time the new server sees a sync key, it imports that key's records from the old API with the same key. If the old API is down, the sync fails before anything is stored, so the next sync retries. The app resets its cursor and re-uploads its data once when its server changes, because revision numbers differ between servers. The server keeps the newest copy of each record, so nothing is lost or duplicated.

**What would you change for a bigger production?**
A managed cluster with several nodes, a managed Postgres (several replicas), Argo CD pulling from Git instead of CI pushing over SSH, images pinned by digest and signed, and secrets from a secret manager.
