# Dockerized CI/CD Pipeline on AWS EC2

A Node.js app that is tested, packaged as a Docker image and deployed to AWS EC2 automatically on every push to `main`.

## Architecture

```mermaid
flowchart LR
    A[Developer] -->|git push| B[GitHub Actions]
    B --> C[Test]
    C -->|pass| D[Build Docker image]
    D --> E[Push to GHCR]
    E --> F[Self-hosted runner on EC2]
    F --> G[Pull image and run container]
    G --> H[Health check]
```

## Tech Stack

| Tool | Purpose |
|---|---|
| Node.js 24, Express | Web application |
| `node:test` | Automated testing |
| Docker | Containerization |
| GitHub Container Registry | Image storage |
| GitHub Actions | CI/CD automation |
| AWS EC2 (Ubuntu) | Hosting |

## Project Structure

```
.
├── .github/workflows/ci.yml
├── src/
│   ├── app.js
│   └── server.js
├── test/app.test.js
├── .dockerignore
├── .gitignore
├── Dockerfile
├── package.json
└── package-lock.json
```

## Run Locally

Without Docker:

```bash
npm install
npm test
npm start
```

With Docker:

```bash
docker build -t docker-cicd-app .
docker run -d -p 3000:3000 --name myapp docker-cicd-app
```

The app runs at `http://localhost:3000`.

| Endpoint | Description |
|---|---|
| `GET /` | Welcome message |
| `GET /health` | Returns `{"status":"ok"}` |

## Pipeline

| Job | Runs on | What it does |
|---|---|---|
| `test` | GitHub-hosted runner | Installs dependencies and runs tests |
| `build` | GitHub-hosted runner | Builds the image and pushes it to GHCR, tagged `latest` and with the commit SHA |
| `deploy` | Self-hosted runner (EC2) | Pulls the image, replaces the container, runs a health check, removes unused images |

Each job runs only if the previous one succeeds.

## Server Setup

1. Launch an Ubuntu EC2 instance.
2. Configure the security group:

   | Port | Source | Purpose |
   |---|---|---|
   | 22 | My IP | SSH |
   | 3000 | 0.0.0.0/0 | Application |

3. Install Docker:

   ```bash
   sudo apt update
   sudo apt install -y docker.io
   sudo usermod -aG docker ubuntu
   ```

4. Add a runner from **Settings → Actions → Runners**, run the commands shown there, then:

   ```bash
   sudo ./svc.sh install
   sudo ./svc.sh start
   ```

## Troubleshooting

| Problem | Fix |
|---|---|
| `permission denied` on `docker.sock` | Restart the runner service |
| `port is already allocated` | Stop whatever is using port 3000 |
| Deploy job waiting | Check `sudo ./svc.sh status` |
| Health check fails | Check `docker logs myapp` |
| Site not loading | Check the port 3000 rule and use `http` |

## Security Notes

- The container runs as a non-root user.
- GHCR login uses the temporary `GITHUB_TOKEN`.
- Keep the repository private when using a self-hosted runner.
- Never commit `.pem` keys, tokens or `.env` files.

## Cleanup

Terminate the EC2 instance and remove the runner from the repository settings to stop ongoing charges.

## Future Improvements

- Nginx reverse proxy with HTTPS
- Docker Compose with MongoDB
- Automatic rollback on failed health check