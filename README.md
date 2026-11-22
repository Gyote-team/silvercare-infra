# SILVERCARE_INFRA

SilverCare infrastructure repository for Docker Compose, Nginx, PostgreSQL, deployment workflows, and operations scripts.

> The deployment and planning documents were adapted from an existing infrastructure baseline. They describe patterns and checks, not proof that this repository has been deployed. Confirm SilverCare's AWS account, domain, image names, secrets, and release SHAs before using any production procedure. The domain in examples is `silvercare.example.com` and is a placeholder.

## Architecture

```mermaid
flowchart LR
    User[Browser / PWA] -->|HTTPS 443| Nginx[Nginx reverse proxy]
    Nginx --> Web[Frontend]
    Nginx --> Backend[Spring backend]
    Backend --> DB[(PostgreSQL + pgvector)]
    Backend --> AI[FastAPI AI backend]
    AI --> S3[(Private S3 document storage)]
    Actions[GitHub Actions] -->|Build and publish images| Registry[Container registry]
    Registry -->|Pinned images| EC2[EC2 + Docker Compose]
    EC2 --> Nginx
```

Only Nginx should be exposed publicly. Keep application and database ports on the private container network.

## Repository layout

- `.github/workflows/`: image release and storage checks
- `docker/`, `compose.production.yml`: service images and runtime composition
- `nginx/`, `postgres/`: reverse proxy and database initialization
- `scripts/`: local setup, deployment, backup, migration, and verification helpers
- `DEPLOYMENT_GUIDE.md`, `EC2_SYDNEY.md`: operational procedures
- `S3_DOCUMENT_STORAGE.md`, `AUDIT.md`, `RESULTS.md`: storage, review, and inherited verification notes
- `planning/`: infrastructure alternatives and cost estimates

## Before deployment

1. Confirm the target AWS account, region, domain, instance, DNS, and budget.
2. Update `.env.production.example` values for the approved SilverCare deployment; do not commit a populated environment file.
3. Verify the frontend, backend, and AI image references and immutable release digests.
4. Set the GitHub Actions variable `DOCKERHUB_USERNAME` and secret `DOCKERHUB_TOKEN`, plus server credentials outside this repository. Do not add credentials, Firebase service accounts, medical documents, or backups.
5. Re-run the checks in the deployment guide and replace inherited evidence with SilverCare-specific results.

Use `DOMAIN=replace-with-real-domain` in the environment template as a reminder to supply an approved hostname. Never deploy with the example domain.

## Related application repositories

- Frontend: [Gyote-team/silvercare-frontend](https://github.com/Gyote-team/silvercare-frontend)
- Backend: [Gyote-team/silvercare-backend](https://github.com/Gyote-team/silvercare-backend)
- AI backend: [Gyote-team/silvercare-AI-backend](https://github.com/Gyote-team/silvercare-AI-backend)

## Local validation

See `DEPLOYMENT_GUIDE.md` for the isolated Docker Compose validation steps. Use synthetic data and test credentials only.