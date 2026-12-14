# CI/CD Deployment API

Let any CI/CD system (GitHub Actions, GitLab CI, Jenkins, Azure DevOps, Bitbucket, plain
`curl`) roll out new images to Kubernetes through K8s Manager. Pipelines only receive a
restricted API key; Kubernetes credentials never leave the server.

Interactive documentation (OpenAPI 3.1): `https://<dashboard>/api/v1/docs/` —
machine-readable spec: `/api/v1/openapi.json`.

## 1. Set up (dashboard → CI/CD Deployments)

1. **New target**: pick the Deployment, the container CI/CD may update, the allowed image
   repositories (`ayoubzarouati/spotlight-backend`, or `ghcr.io/myorg/*` for a whole
   organization) and the allowed operations.
2. **New API key**: choose the target(s), the operations (CI usually needs only `deploy` and
   `status`), an expiry and optionally an IP allowlist. Copy the key — it is shown **once**.
3. Store `K8S_MANAGER_URL` and `K8S_MANAGER_API_KEY` in your CI secret store.
4. The **Documentation** tab generates ready-to-paste examples for each target.

## 2. Endpoints

All requests: `Authorization: Bearer k8sm_<id>_<secret>`, `Content-Type: application/json`.

| Method | Path | Operation |
|---|---|---|
| POST | `/api/v1/deploy/{namespace}/{deployment}` | `deploy` — roll out a new image (also `POST /deploy/{namespace}/{deployment}`) |
| PATCH | `/api/v1/deploy/{namespace}/{deployment}/image` | `image` — update the image only |
| POST | `/api/v1/deploy/{namespace}/{deployment}/restart` | `restart` — rolling restart |
| POST | `/api/v1/deploy/{namespace}/{deployment}/rollback` | `rollback` — previous or given `revision` |
| GET | `/api/v1/deploy/{namespace}/{deployment}/status` | `status` — replicas, images, conditions, last operation |
| GET | `/api/v1/deploy/{namespace}/{deployment}/history` | `history` — revisions (images, change cause) and operations |
| GET | `/api/v1/deploy/{namespace}/{deployment}/logs?tail=200&sinceSeconds=600` | `logs` — up to 5 pods |
| GET | `/api/v1/deployments/operations/{operationId}` | operation status and log |

Deploy request (only these fields are accepted — no YAML, commands or other changes):

```json
{
  "image": "ayoubzarouati/spotlight-backend:v2.4.0",
  "container": "spotlight-backend",
  "wait": true,
  "timeout": 180,
  "autoRollback": true,
  "changeCause": "commit 3f2a9c1",
  "imagePullPolicy": "IfNotPresent"
}
```

`tag` or `digest` may replace `image` to change only the tag/digest of the current image.

### Responses

| HTTP | Meaning |
|---|---|
| 200 | Completed (`wait: true`) — the rollout really finished: all replicas updated and available |
| 202 | Started (`wait: false`, default) — poll `statusUrl` |
| 400 | Invalid request / image (`INVALID_REQUEST`, `INVALID_IMAGE`, `INVALID_JSON`) |
| 401 | `INVALID_API_KEY`, `API_KEY_EXPIRED`, `API_KEY_REVOKED` |
| 403 | `UNAUTHORIZED_DEPLOYMENT`, `REPOSITORY_NOT_ALLOWED`, `CONTAINER_NOT_ALLOWED`, `IP_NOT_ALLOWED`, `HTTPS_REQUIRED` |
| 404 | `NAMESPACE_NOT_FOUND`, `DEPLOYMENT_NOT_FOUND`, `CONTAINER_NOT_FOUND` |
| 409 | `OPERATION_IN_PROGRESS` (one operation at a time per Deployment; `operationId` of the running one) |
| 413 | `PAYLOAD_TOO_LARGE` (16 KB) |
| 422 | `IMAGE_PULL_FAILED`, `CRASH_LOOP`, `ROLLOUT_FAILED`, `IDEMPOTENCY_KEY_REUSED` |
| 429 | `RATE_LIMITED`, `API_KEY_LOCKED`, `TOO_MANY_FAILURES` |
| 503 | `KUBERNETES_UNAVAILABLE` |
| 504 | `ROLLOUT_TIMEOUT` (the rollout may still finish later) |

```json
{
  "success": true,
  "operationId": "deploy_9f2c4e1a7b3d5c60",
  "namespace": "production",
  "deployment": "spotlight-backend",
  "image": "ayoubzarouati/spotlight-backend:v2.4.0",
  "previousImage": "ayoubzarouati/spotlight-backend:v2.3.9",
  "status": "completed",
  "revision": 12,
  "replicas": { "desired": 2, "ready": 2, "available": 2, "updated": 2 },
  "message": "Deployment completed successfully",
  "statusUrl": "/api/v1/deployments/operations/deploy_9f2c4e1a7b3d5c60",
  "requestId": "4f1c…"
}
```

Headers: send `Idempotency-Key` (8–128 chars) so retries return the original operation
instead of starting a second rollout; every response carries `X-Request-Id`.

## 3. What a rollout does

1. Authenticates the key (hash, expiry, revocation, IP allowlist) and checks the scope.
2. Validates namespace, Deployment, container and image (repository allow-list).
3. Patches **only** the container image (strategic merge patch) and records a change cause;
   replicas, env, ConfigMaps, Secrets, volumes, resources, probes, selectors, affinity and
   tolerations are untouched. The Deployment is never deleted or re-created.
4. Kubernetes performs its rolling update; K8s Manager follows it and fails fast on
   `ErrImagePull`/`ImagePullBackOff`, crash loops or an exceeded progress deadline.
5. With `autoRollback: true` a failed rollout is reverted to the previous revision.
6. Everything is recorded (operation log, audit log with key id, IP and request id).

## 4. Pipelines

### GitHub Actions

```yaml
name: Build and deploy
on:
  push:
    branches: [main]
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: ayoubzarouati/spotlight-backend:${{ github.sha }}
      - name: Deploy through K8s Manager
        env:
          K8S_MANAGER_URL: ${{ secrets.K8S_MANAGER_URL }}
          K8S_MANAGER_API_KEY: ${{ secrets.K8S_MANAGER_API_KEY }}
        run: |
          response=$(curl --fail-with-body -sS -X POST \
            "$K8S_MANAGER_URL/api/v1/deploy/production/spotlight-backend" \
            -H "Authorization: Bearer $K8S_MANAGER_API_KEY" \
            -H "Content-Type: application/json" \
            -H "Idempotency-Key: ${{ github.run_id }}-${{ github.run_attempt }}" \
            -d '{"image": "ayoubzarouati/spotlight-backend:${{ github.sha }}", "container": "spotlight-backend", "wait": true, "timeout": 300, "autoRollback": true}') || {
              echo "::error::Deployment failed: $response"; exit 1; }
          echo "$response"
```

`--fail-with-body` makes the step fail on 4xx/5xx (failed rollout, timeout, refused key)
while printing the error code.

### GitLab CI

```yaml
deploy:
  stage: deploy
  image: curlimages/curl:8.11.1
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
  script:
    - >
      curl --fail-with-body -sS -X POST "$K8S_MANAGER_URL/api/v1/deploy/production/spotlight-backend"
      -H "Authorization: Bearer $K8S_MANAGER_API_KEY" -H "Content-Type: application/json"
      -H "Idempotency-Key: $CI_PIPELINE_ID-$CI_JOB_ID"
      -d "{\"image\": \"ayoubzarouati/spotlight-backend:$CI_COMMIT_SHA\", \"wait\": true, \"autoRollback\": true}"
```

### Jenkins

```groovy
stage('Deploy') {
  steps {
    withCredentials([string(credentialsId: 'k8s-manager-api-key', variable: 'K8S_MANAGER_API_KEY'),
                     string(credentialsId: 'k8s-manager-url', variable: 'K8S_MANAGER_URL')]) {
      sh '''
        curl --fail-with-body -sS -X POST "$K8S_MANAGER_URL/api/v1/deploy/production/spotlight-backend" \
          -H "Authorization: Bearer $K8S_MANAGER_API_KEY" -H "Content-Type: application/json" \
          -d "{\\"image\\": \\"ayoubzarouati/spotlight-backend:$GIT_COMMIT\\", \\"wait\\": true}"
      '''
    }
  }
}
```

Azure DevOps and Bitbucket examples are generated per target in the dashboard.

## 5. Security model

- Keys: `k8sm_<12 hex id>_<256-bit secret>`, stored as SHA-256 hashes, compared in constant
  time, shown once. Expiry, revocation, rotation (optionally with a grace period), IP allowlist.
- Scope: a key reaches only its targets and operations; a target pins one container and the
  allowed image repositories. Unknown and unauthorized targets get the same 403 (no enumeration).
- Kubernetes: rollouts run as `k8s-manager-deployer`, bound per namespace, able only to
  read/patch Deployments and read ReplicaSets, pods, logs and events — never Secrets.
- Transport: HTTPS required except from localhost (`DEPLOY_API_ALLOW_HTTP=true` to override,
  not recommended). CORS is not used as a security mechanism.
- Abuse: rate limits per IP (300/min), per key (60/min), per target (10 deploys/min); 10 bad
  secrets lock a key id for 15 minutes; 20 failed authentications block an IP for 10 minutes.
- Audit: every call is logged with key id, IP, request id and result; secrets never appear in logs.
