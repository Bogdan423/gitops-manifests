# gitops-manifests

Навчальний проєкт: застосунок на Spring Boot, CI/CD у GitHub Actions та розгортання через Argo CD.

- `src` – застосунок, який на `GET /` повертає `Hello, World!`
- `Dockerfile` – багатоетапне збирання образу
- `k8s` – маніфести Deployment, Service та Ingress
- `.github/workflows/ci-cd.yml` – тести, аналіз SonarQube Cloud, публікація образу в GHCR, оновлення маніфесту, сповіщення у Slack

Потрібні секрети репозиторію: `SONAR_TOKEN`, `SLACK_WEBHOOK_URL`.
