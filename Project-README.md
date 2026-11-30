# Kanban Dashboard – CI/CD with Docker, Jenkins & AWS EC2

React + TypeScript + Vite Kanban task manager, containerised with Docker and deployed
automatically to AWS EC2 through a Jenkins pipeline.

```
GitHub ──webhook──▶ Jenkins (EC2) ─▶ docker build ─▶ Docker Hub ─▶ deploy on EC2 ─▶ health check ─▶ rollback on fail
```

## Application facts
| Item | Value |
|---|---|
| Stack | React 18, TypeScript, Vite, Tailwind |
| Build | `npm ci && npm run build` → `dist/` (static files) |
| Dev port | 5173 (`npm run dev`) |
| Env variables | None (data kept in browser localStorage) |
| Runtime | nginx serving `dist/` on **8080** inside the container |

## Run locally
```bash
npm ci
npm run dev            # http://localhost:5173
curl -I http://localhost:5173
```

## Docker
```bash
docker build -t kanban-dashboard:local .
docker run -d --name kanban -p 3000:8080 --memory=256m --cpus=0.5 kanban-dashboard:local
curl http://localhost:3000/healthz      # ok
docker inspect -f '{{.Config.User}}' kanban     # nginx  (non-root)
docker inspect -f '{{.State.Health.Status}}' kanban
```
Security: multi-stage build, alpine + unprivileged nginx, non-root `USER`, `.dockerignore`,
no secrets in image, single exposed port, HEALTHCHECK.

## AWS EC2 setup (Ubuntu 22.04, t2.micro/t3.small)
Security group inbound: **22** (My IP), **8080** Jenkins (My IP + GitHub webhook), **3000** app (0.0.0.0/0).
```bash
sudo apt update && sudo apt install -y docker.io openjdk-17-jre curl
# Jenkins (see jenkins.io/doc/book/installing/linux for the current repo key steps)
sudo usermod -aG docker ubuntu && sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```
Add 1–2 GB swap on t2.micro so the Vite build doesn't run out of memory.

## Jenkins setup
1. Plugins: Git, GitHub, Pipeline, Docker Pipeline, Credentials Binding.
2. Credentials → add `dockerhub-creds` (Username + Docker Hub access token).
3. New Item → Pipeline → *Pipeline script from SCM* → this repo → `Jenkinsfile`.
4. Build Triggers → tick **GitHub hook trigger for GITScm polling**.
5. Edit `IMAGE_NAME` in the Jenkinsfile to your Docker Hub repo.

## GitHub webhook
Repo → Settings → Webhooks → Payload URL `http://<EC2_PUBLIC_IP>:8080/github-webhook/`,
content type `application/json`, event: push.

## Pipeline stages
Checkout → Docker Build & Tag (`<build-no>` + `<git-sha>`) → Registry Login & Push →
Deploy (new container beside old) → Health Check (Docker HEALTHCHECK + curl) →
Switch Traffic → post: rollback to previous image on failure.

## Resource limits
`--memory=256m --cpus=0.5`: the app is static files served by nginx (idle ≈ 10–20 MB RAM),
so 256 MB leaves headroom while leaving the rest of the instance for Jenkins.

## Zero-downtime strategy
Blue-green style: the new container starts on a temporary port and must be healthy before
the old one is removed. (There is a brief swap on the final port; a reverse proxy in front
would make it fully seamless.)

## Deliverables
- App URL: `http://<EC2_PUBLIC_IP>:3000`
- Docker Hub: `https://hub.docker.com/r/<user>/kanban-dashboard`
- Jenkins: `http://<EC2_PUBLIC_IP>:8080`

## Evidence checklist
- [ ] App running locally (screenshot / curl)
- [ ] `docker build` success + `docker inspect` showing non-root user
- [ ] Docker Hub repo showing versioned tags
- [ ] EC2 instance + security group rules
- [ ] Jenkins plugins, credentials (masked), job config
- [ ] Successful run with all stage views; one **failed** run + console log + rollback
- [ ] Webhook delivery 200 + auto-triggered build
- [ ] `docker ps`, `docker logs kanban-app`, health status
- [ ] Browser showing the app on the EC2 public IP

Webhook test
