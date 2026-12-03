# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Host | React static site (S3 + CloudFront) | Static files | CDN edge | dev |
| API Service | FastAPI on ECS/Fargate | Python 3.12 | 1-2 tasks | dev |
| Reminder Worker | FastAPI worker on ECS/Fargate | Python 3.12 | 1 task | dev |
| Database | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | single instance | dev |
| Queue | Redis (redis:7-alpine) on ECS/Fargate | Redis 7 | single instance | dev |
| Email | SendGrid | SaaS | managed | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_SPA_Host["SPA Host<br/>React static site (S3 + CloudFront)"]
  n_API_Service["API Service<br/>FastAPI on ECS/Fargate"]
  n_Reminder_Worker["Reminder Worker<br/>FastAPI worker on ECS/Fargate"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL 16"]
  n_Queue["Queue<br/>Redis (redis:7-alpine) on ECS/Fargate"]
  n_Email["Email<br/>SendGrid"]
  n_SPA_Host -->|"HTTPS"| n_API_Service
  n_API_Service -->|"TCP/TLS"| n_Database
  n_API_Service -->|"TCP"| n_Queue
  n_Reminder_Worker -->|"TCP"| n_Queue
  n_Reminder_Worker -->|"TCP/TLS"| n_Database
  n_Reminder_Worker -->|"HTTPS"| n_Email
```
<!-- sdlc:auto:end topology -->
