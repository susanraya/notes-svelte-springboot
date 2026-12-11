# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Static Hosting | AWS S3 + CloudFront (static site, one origin) | Static build of Svelte 5 SPA | CDN edge delivery; serves one user cheaply | dev |
| Spring Boot API | AWS Elastic Beanstalk (or ECS Fargate), separate origin | Java 21 / Spring Boot 4.1 | Single small instance; health endpoint only | dev |
| PostgreSQL | AWS RDS for PostgreSQL 16 | PostgreSQL 16 | Single small instance; unused by core app | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_SPA_Static_Hosting["SPA Static Hosting<br/>AWS S3 + CloudFront (static site, one origin)"]
  n_Spring_Boot_API["Spring Boot API<br/>AWS Elastic Beanstalk (or ECS Fargate), separate origin"]
  n_PostgreSQL["PostgreSQL<br/>AWS RDS for PostgreSQL 16"]
  n_SPA_Static_Hosting -->|"HTTPS"| n_Spring_Boot_API
  n_Spring_Boot_API -->|"TCP/5432 (TLS)"| n_PostgreSQL
```
<!-- sdlc:auto:end topology -->
