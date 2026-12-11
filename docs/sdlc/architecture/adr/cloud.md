<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Azure
- GCP

## Decision Outcome

Chosen option: AWS, because Hosts the SPA as static files via S3/CloudFront on one origin and the Spring Boot API on a separate origin, cheaply serving a single user's browser; everything meaningful runs client-side.

## Consequences

Three provisioned services (static hosting, app, RDS) for an app that is mostly static, accepted because AWS is the only approved hosting and delivers static files reliably and cheaply.
<!-- sdlc:auto:end adr -->