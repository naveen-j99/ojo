<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-03

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- GCP
- Azure

## Decision Outcome

Chosen option: AWS, because Approved stack. Runs the SPA (S3/CloudFront), API and reminder worker (ECS/Fargate), Redis and RDS PostgreSQL, keeping modest-scale cost low.

## Consequences

More service wiring than a single PaaS, but the default here with headroom to grow.
<!-- sdlc:auto:end adr -->