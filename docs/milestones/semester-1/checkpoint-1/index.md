---
title: Checkpoint 1
description: MVP implementation progress and remaining risks.
sidebar_label: Checkpoint 1
sidebar_position: 0
---

import StaticLink from '@site/src/components/StaticLink';

# Checkpoint 1 — MVP Progress

**Project:** ApontaUA  
**Milestone:** #2 — Checkpoint — MVP Progress  
**Review date:** 2 December 2026  
**Milestone due date:** 24 November 2026  
**Status:** Open

<StaticLink to="/ms3/checkpoint-presentation.pdf" target="_blank" rel="noopener noreferrer">Open the Checkpoint presentation (PDF)</StaticLink>

## Executive Summary

The integrated `dev` branch contains a working technical foundation for the MVP: a React and TypeScript single-page application, a modular FastAPI backend, PostgreSQL persistence, object storage support, automated tests, linting, health checks and local performance-test artefacts. The available interface is still an initial application and course-management page; it is not a complete frontend for all product workflows.

Several deployment and product capabilities remain open. In particular, institutional identity integration with the University of Aveiro IdP/WSO2 has not been implemented, and remote deployment work is under review in [PR #131 — Remote Deployment](https://github.com/APONTAUA/FullStack-ApontaUA/pull/131). The milestone remains open. The issue subset below does not establish that the full milestone is complete.

## Integrated MVP Progress

### Application and API

The application in `dev` uses a React, TypeScript and Vite SPA with a modular-monolith FastAPI backend. The backend uses asynchronous SQLAlchemy, PostgreSQL, Alembic and `uv`; Python dependencies are locked in `uv.lock`, and the frontend uses `package-lock.json`.

The registered API router includes:

- Health endpoints: `GET /api/v1/health/live` and `GET /api/v1/health/ready`.
- Course operations: list, retrieve, create, update and delete.
- Curricular-unit operations: list, retrieve, create, update and delete.
- Topic operations: list by curricular unit, retrieve, create, update, delete and reorder.
- Material publication through `POST /api/v1/materiais`, with format and size validation.

Readiness checks PostgreSQL and MinIO. Reputation service modules and rules exist, but the current router does not register reputation REST endpoints. The interface currently provides an initial application and a course-management page, not every planned user journey.

### Infrastructure and persistence

The development `compose.yaml` brings together the frontend/Vite server, API, PostgreSQL and NGINX. NGINX routes `/api/v1` to the API and other traffic to the frontend. PostgreSQL data and local files use named persistent volumes.

MinIO object storage and file metadata are present in `dev`. The bucket is private; the storage service supports object operations and presigned URLs, and metadata is stored in the database. The repository includes `minio/Server.Dockerfile` and `minio/entrypoint.sh`.

The repository also contains `scripts/backup.sh` and `scripts/restore-test.sh` for backup and restore testing, including GPG encryption. This does not establish that an institutional operational backup policy has been approved.

### Identity and authorization

Permission checks exist, but institutional identity is not integrated. Until the authentication and role-management epics are implemented, some protected routes use `X-Dev-Role` and `X-Dev-User-Id` headers, restricted to `development` or `test`. Integration with the University of Aveiro IdP/WSO2 remains pending.

### Tests and code quality

The backend has pytest/pytest-asyncio tests and fixtures in `backend/tests/`. Tests use in-memory SQLite for isolation; PostgreSQL remains the application's runtime database. The frontend uses Vitest and Testing Library, with basic tests for the application and course-management page. Frontend coverage is limited and does not establish complete critical-journey or end-to-end coverage.

Ruff is configured for backend linting and Oxlint for the frontend. The CI workflow runs backend tests and lint, frontend tests/lint/build, and Docker Compose configuration validation for pull requests to `dev`. A separate workflow checks pull-request direction for `dev` and `main`. This documentation does not claim that a particular GitHub Actions run passed.

### Health, logging and performance

The application configures logging and request identifiers, and readiness handles dependency failures. Related tests are in `backend/tests/test_health.py` and `backend/tests/test_observability.py`.

Performance scenarios in `performance/locustfile.py` are restricted to an isolated local stack. The 19 November 2026 artefacts in `performance/results/2026-11-19/` include CSV files, an HTML report and an SVG chart. The recorded run produced 470 requests with zero failures, an aggregate mean of approximately 5.64 ms, median of 4 ms, P95 of 12 ms and maximum of 40 ms. It tested up to 10 concurrent users for approximately 90 seconds at levels of 1, 5 and 10 users, against `GET /api/v1/health/live`, `GET /api/v1/health/ready` and `GET /api/v1/cursos`.

These are measurements from that local environment and run, not performance targets or evidence of capacity for 300 users. Upload, material access, search and high concurrency were not exercised. Hardware and environment conditions are stated only where recorded in the source artefacts.

## Work Under Review and Open Work

Remote deployment is proposed in [PR #131](https://github.com/APONTAUA/FullStack-ApontaUA/pull/131), from `126-remote-deployment` to `dev`. It is still open and is not included in the `dev` commit reviewed for this checkpoint. The PR includes deployment Compose configuration, an NGINX gateway, TLS and host-path configuration, an operational helper and documentation.

The PR was exercised locally with isolated volumes: PostgreSQL, MinIO, API and web services became healthy; the bucket rejected anonymous access; a restricted user could operate on objects without administrative permissions; and objects persisted after service restart. Development volumes were not used. This local validation is not a remote deployment validation.

Known limitations of that validation:

- The local Docker daemon refused to start API/web with `no-new-privileges:true`; integrated validation passed with a temporary override disabling that option. The exact configuration still needs validation on the target host.
- Clean MinIO builds produced identical binaries, but full images had different IDs; bit-for-bit reproducibility was not demonstrated.
- The MinIO version reference is pinned in the Dockerfile, but the binary reports `DEVELOPMENT.GOGET`, reducing version clarity.
- No remote deployment, institutional TLS certificate validation or GHCR publication was confirmed.
- The MinIO release/community repository used is archived, creating a maintenance and future-update risk.

The `.env.production.example` had uncommitted local changes in the reviewed working tree; those changes are not counted as integrated or validated work.

## Performance Results and Limits

| Measure | Recorded result |
| --- | ---: |
| Requests | 470 |
| Failures | 0 |
| Aggregate mean | ~5.64 ms |
| Median | 4 ms |
| P95 | 12 ms |
| Maximum | 40 ms |
| Concurrent users | Up to 10 |
| Run duration | Approximately 90 seconds |

The run covered only the three health/course GET endpoints listed above, in an isolated local stack. It does not demonstrate capacity for 300 users or performance of material uploads, searches or downloads.

## Risks and Dependencies

- **Institutional identity:** IdP/WSO2 integration is outstanding; development headers are not a production authentication solution.
- **Remote deployment:** the deployment PR has not been merged or validated on the target host; host-specific Docker behavior and institutional TLS remain to be confirmed.
- **MinIO maintenance:** the selected community repository is archived, and image version identification remains unclear.
- **Performance evidence:** results are local, limited to 10 users and a small set of GET endpoints.
- **Frontend completeness:** the integrated SPA covers only an initial application and course-management page.
- **Legal and project documentation:** the `docs/ms3/legal/` materials document analysis, including license inventories, DSA assessment, UA regulatory context, traceability and pending legal questions. They do not replace legal review or confirmation by supervisors.
- **Backup governance:** scripts exist, but no institutional operational backup policy is claimed as approved.

The referenced development-container and branching guidance are maintained in the application repository.

## Issue Status

Status was checked on GitHub on 2 December 2026. The milestone contains additional issues beyond those listed here.

| User story | Issue | Status |
| --- | --- | --- |
| US-065 — Containerized Application Environment | [#75](https://github.com/APONTAUA/FullStack-ApontaUA/issues/75) | Closed |
| US-066 — Automated Build and CI Pipeline | [#76](https://github.com/APONTAUA/FullStack-ApontaUA/issues/76) | Closed |
| US-067 — Remote Application Deployment | [#77](https://github.com/APONTAUA/FullStack-ApontaUA/issues/77) | Open; [PR #131](https://github.com/APONTAUA/FullStack-ApontaUA/pull/131) is also open |
| US-068 — Persistent Storage and Backup Management | [#78](https://github.com/APONTAUA/FullStack-ApontaUA/issues/78) | Closed |
| US-069 — Application Health Monitoring and Logging | [#79](https://github.com/APONTAUA/FullStack-ApontaUA/issues/79) | Closed |
| US-070 — Automated Testing and Code Quality | [#80](https://github.com/APONTAUA/FullStack-ApontaUA/issues/80) | Closed |
| US-071 — Performance and Load Testing | [#81](https://github.com/APONTAUA/FullStack-ApontaUA/issues/81) | Open, despite performance tools and results being present in the repository |
| US-072 — Deployment Security and Configuration Management | [#82](https://github.com/APONTAUA/FullStack-ApontaUA/issues/82) | Closed |

## Conclusion

The `dev` branch contains a substantial technical foundation for the MVP, with application services, persistence, automated checks, observability and local performance evidence. Remote deployment and institutional identity remain important dependencies, and several user-facing workflows are not yet represented in the current frontend. The milestone remains open; the status of this issue subset is not sufficient to declare it complete.
