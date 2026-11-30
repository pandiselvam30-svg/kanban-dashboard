# Kanban Task Manager: CI/CD with Docker, Jenkins and AWS EC2

Guvi Project 02: Deploy Your Code on a Docker Container using Jenkins on AWS.

A React + TypeScript + Vite Kanban task manager, packaged as a Docker image and deployed
to an AWS EC2 server automatically by a Jenkins pipeline whenever code is pushed to GitHub.

| Item | Value |
|---|---|
| Source repo | https://github.com/pandiselvam30-svg/kanban-dashboard |
| Docker Hub image | https://hub.docker.com/r/pandisp/kanban-dashboard |
| Live URL (during testing) | http://13.204.84.80:3000 |
| Jenkins (during testing) | http://13.204.84.80:8080 |
| Region / server | AWS ap-south-1 (Mumbai), Ubuntu Server 24.04 LTS, t3.small, 20 GiB gp3 |

> The EC2 server was shut down after testing to avoid AWS charges, so the URLs above are
> not live now. All evidence is in the screenshots section. The setup can be recreated by
> following this document.

## 1. Architecture

```
Developer --git push--> GitHub --webhook--> Jenkins (EC2)
                                              |
                         1. Checkout          |
                         2. docker build -----+
                         3. push to Docker Hub|
                         4. start new container beside the old one
                         5. health check
                         6. switch traffic to the new container
                                              v
                                  App on EC2 port 3000
```

## 2. The application

- React 18 + TypeScript + Vite + Tailwind. Drag-and-drop Kanban board.
- No backend and no environment variables; tasks are stored in the browser (localStorage).
- Build: `npm ci && npm run build` produces static files in `dist/`.
- Dev server: `npm run dev` on port 5173.

Run locally:
```bash
npm ci
npm run dev        # http://localhost:5173
```

## 3. Docker

Files: `Dockerfile`, `nginx.conf`, `.dockerignore`.

- **Multi-stage build.** Stage 1 (`node:22-alpine`) installs dependencies and builds the app.
  Stage 2 (`nginxinc/nginx-unprivileged:1.27-alpine`) contains only the built files, so the
  final image has no Node.js, source code or `node_modules`.
- **Non-root.** The container runs as the `nginx` user and listens on port 8080 (inside the container).
- **Health check.** `HEALTHCHECK` calls `/healthz`, which nginx answers with `ok`.
- **SPA routing.** `try_files ... /index.html` in `nginx.conf` for single-page-app routes.
- **`.dockerignore`** keeps `node_modules`, `.git`, `dist`, env files and logs out of the build
  context.

Manual commands (what the pipeline automates):
```bash
docker build -t pandisp/kanban-dashboard:local .
docker run -d --name kanban-app --memory=256m --cpus=0.5 -p 3000:8080 pandisp/kanban-dashboard:local
curl http://localhost:3000/healthz      # ok
```

## 4. AWS EC2 setup

- Ubuntu Server 24.04 LTS, `t3.small`, 20 GiB gp3, default VPC with auto-assigned public IP.
- Key pair `kanban-key` (RSA, .pem) for SSH.
- Security group `kanban-sg`, inbound rules:

| Port | Source | Purpose |
|---|---|---|
| 22 | My IP | SSH |
| 8080 | 0.0.0.0/0 | Jenkins UI and GitHub webhook |
| 3000 | 0.0.0.0/0 | The application |

Software installed on the server:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io openjdk-21-jre fontconfig curl wget git
sudo systemctl enable --now docker
# Jenkins LTS installed from the official .deb package
wget https://get.jenkins.io/debian-stable/jenkins_2.568.2_all.deb
sudo apt install -y ./jenkins_2.568.2_all.deb
sudo usermod -aG docker jenkins      # lets Jenkins run docker commands
sudo systemctl enable --now jenkins
```

## 5. Jenkins configuration

- Plugins: Git, GitHub, Pipeline, Credentials Binding, Docker Pipeline.
- Credential `dockerhub-creds` (Username with password): Docker Hub username `pandisp` and a
  Docker Hub **access token** (not the account password). The token is stored in Jenkins and
  never appears in the repository or in the logs.
- Job `kanban-dashboard-pipeline`: Pipeline script from SCM, Git repo above, branch `*/main`,
  script path `Jenkinsfile`, trigger "GitHub hook trigger for GITScm polling".

## 6. The pipeline (`Jenkinsfile`)

| Stage | What it does |
|---|---|
| Checkout | Pulls the code from GitHub and records the short commit id |
| Docker Build & Tag | Builds the image, tagged with the Jenkins build number and the git commit id |
| Registry Login & Push | Logs in to Docker Hub with the stored credential and pushes both tags |
| Deploy (blue-green) | Starts the new container (`kanban-app-new`) on port 3001 next to the running one |
| Health Check | Waits until Docker reports the new container `healthy`, then requests the page |
| Switch Traffic | Only if healthy: removes the old container and starts the new image on port 3000 |
| Post actions | On failure removes the failed container (and restores the previous image if the old container is gone); prunes dangling images |

Resource limits on the running container: `--memory=256m --cpus=0.5`. The app is static files
served by nginx, so this is plenty and leaves the rest of the 2 GiB server for Jenkins.
`--restart unless-stopped` brings the container back after a server reboot.

### Zero-downtime approach

The new version is started and verified **before** the running version is touched. If the new
version fails its health check, traffic never moves to it. When the check passes, the old
container is replaced; there is a brief moment (a few seconds) while the container is swapped on
the final port, so this is minimal downtime, not a perfect zero-downtime release. A reverse proxy
in front of the containers would remove that gap.

### Webhook

GitHub repo, Settings, Webhooks: payload URL `http://13.204.84.80:8080/github-webhook/`,
content type `application/json`, event: push. A push to `main` now starts a build with no
manual click (log says "Started by GitHub push").

## 7. Build history and results

| Build | Result | What happened |
|---|---|---|
| #1 | Failed | `tsc: Permission denied` during `npm run build` inside Docker (see Troubleshooting) |
| #2 | Success | After the fix, full pipeline ran and the app deployed on port 3000 |
| #3 | Success | Started automatically by the GitHub webhook |
| #4 | Success | Failure test with a health-check path that still returned 200 (see Lessons) |
| #5 | Failed | Deliberately broken health check (wrong port). Failed at the Health Check stage; Switch Traffic was skipped, so the running version stayed in place |
| #6 | Success | Fixed by reverting the bad commit; a new healthy container replaced the old one |

## 8. Troubleshooting and lessons learned

1. **Build #1: `tsc: Permission denied`.** The Docker build context was about 198 MB because
   `node_modules` had been committed to GitHub and there was no `.dockerignore` in the repo.
   Windows-built files in `node_modules` lost their execute permission on Linux, so `tsc` could not
   run. Fix: added `.dockerignore` and `.gitignore`, removed `node_modules` from Git
   (`git rm -r --cached node_modules`), cleaned the Jenkins workspace and rebuilt.
2. **Jenkins install.** The Jenkins apt repository key had expired, so Jenkins was installed from
   the official `.deb` package instead.
3. **Wrong AMI.** The first EC2 launch failed because a SQL Server image was selected by mistake;
   Ubuntu Server 24.04 LTS was chosen instead.
4. **Failure test (#4).** Changing the health-check path to `/broken` did not fail the build,
   because the nginx single-page-app fallback returns the home page (HTTP 200) for every path.
   Using a wrong port (`9999`) produced a real failure in #5.
5. **Rollback behaviour.** In build #5 the old container was never removed because the health
   check failed before the switch stage, so protection came from the blue-green order. The
   explicit rollback code in the `post` section is a second safety net for failures after the
   old container has already been removed.

## 9. Security notes

- Container runs as a non-root user; no secrets in the image or repo.
- Docker Hub token kept only in Jenkins credentials; deleted after the project.
- SSH (22) restricted to my IP. Ports 8080 and 3000 are open to the internet because GitHub
  webhooks and public access need them; Jenkins is protected by a login.
- Known limitation: Jenkins runs over plain HTTP in this demo. A production setup would put
  HTTPS and a reverse proxy in front.
- `npm audit` reports vulnerabilities in the app's third-party libraries (for example the
  deprecated `react-beautiful-dnd`); these were left unchanged because the project's scope is
  the deployment pipeline.

## 10. Cleanup (cost control)

After the evidence was collected, the EC2 instance was **terminated**, the Docker Hub access
token was deleted, and a billing budget alert was kept for a few days.

## 11. Screenshots

1. App running locally (`localhost:5173`)
   <img width="2995" height="1746" alt="image" src="https://github.com/user-attachments/assets/4869f8a5-0f43-423e-aed9-551c8dd7cb49" />

2. Docker build and container output / `docker inspect` showing the `nginx` user
   <img width="2328" height="1218" alt="image" src="https://github.com/user-attachments/assets/5ccb4fa8-5c05-4e58-8917-fdbfb23de2b1" />

3. EC2 instance and `kanban-sg` security group rules
   <img width="2392" height="1128" alt="image" src="https://github.com/user-attachments/assets/3d72c21a-9f36-43dd-94b7-d82120cfd616" />
   <img width="1867" height="901" alt="image" src="https://github.com/user-attachments/assets/8d9e4be5-2f3f-42d6-b1ef-69bb491e5512" />


4. Jenkins dashboard, plugin list, credentials list, job configuration
   <img width="2391" height="1226" alt="image" src="https://github.com/user-attachments/assets/860f2000-deb2-4096-b99e-bfb1a1de15e0" />
   <img width="2367" height="999" alt="image" src="https://github.com/user-attachments/assets/04786f60-fc0c-47fc-b8d0-7aa40b5eddd4" />
   <img width="2380" height="1250" alt="image" src="https://github.com/user-attachments/assets/a63b7697-5d94-4491-b0f0-6cc583ead403" />
   <img width="2392" height="1167" alt="image" src="https://github.com/user-attachments/assets/451cc389-38e9-49e3-acc9-ecf57180bb72" />


5. Build #1 failure log (`tsc: Permission denied`)
   <img width="1323" height="598" alt="image" src="https://github.com/user-attachments/assets/ebe8ad01-2a62-4abc-8631-cae9fe59407c" />

6. Successful build Stage View (#2 and #6) and the end of the console log
   <img width="1915" height="762" alt="image" src="https://github.com/user-attachments/assets/76838948-1a95-4523-8014-ce0758c327f8" />
   <img width="1572" height="896" alt="image" src="https://github.com/user-attachments/assets/22a622b9-6c83-4973-af74-b31992b24762" />
   <img width="1917" height="957" alt="image" src="https://github.com/user-attachments/assets/2e72aed9-ad69-4300-9226-7a2a5cf30ec3" />
   
7. GitHub webhook delivery with a green tick, and a build "Started by GitHub push"
 <img width="2365" height="1221" alt="image" src="https://github.com/user-attachments/assets/9988ae6a-6948-4a11-8ce3-192d1a812a7b" />
 <img width="2345" height="1057" alt="image" src="https://github.com/user-attachments/assets/f0ee3440-7fd4-48f7-808d-cc69276456e6" />

8. Build #5 Stage View with the failed Health Check stage and skipped Switch Traffic
   <img width="2372" height="1294" alt="image" src="https://github.com/user-attachments/assets/7c4a59e6-d897-42d7-a664-89a59899ef65" />
   <img width="2352" height="1191" alt="image" src="https://github.com/user-attachments/assets/b34d7769-1e63-426f-9dc8-b2b35b9c7cda" />

9. `docker ps`, `docker images`, `docker inspect`, `docker stats` on the server
    <img width="2352" height="400" alt="image" src="https://github.com/user-attachments/assets/0c5ae7d9-8888-45a1-bbcf-a8aa625a35d7" />

    
10. Docker Hub tags page and the app running at `http://13.204.84.80:3000`
    <img width="2340" height="1191" alt="image" src="https://github.com/user-attachments/assets/9df2b1ce-e2c8-4279-871b-67906b0f9002" />
    <img width="2346" height="1069" alt="image" src="https://github.com/user-attachments/assets/b59bbfe4-2c51-45b1-ae22-44835ac49f58" />
    <img width="2364" height="1247" alt="image" src="https://github.com/user-attachments/assets/e4c305d3-0d5c-4f0b-a9f7-a2a9d900115d" />



    

