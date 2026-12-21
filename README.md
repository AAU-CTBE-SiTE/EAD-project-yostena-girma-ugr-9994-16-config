# MindCare – Spring Cloud Config Repository

This repository stores **centralized configuration** for the MindCare Psychiatric Clinic Appointment Management System.

It is consumed by the Spring Cloud Config Server in the main application repository:

- Main app: [AAU-CTBE-SiTE/EAD-project-yostena-girma-ugr-9994-16](https://github.com/AAU-CTBE-SiTE/EAD-project-yostena-girma-ugr-9994-16)
- This config repo: [AAU-CTBE-SiTE/EAD-project-yostena-girma-ugr-9994-16-config](https://github.com/AAU-CTBE-SiTE/EAD-project-yostena-girma-ugr-9994-16-config)

## Purpose

Per the MindCare technical plan, Config Server reads per-service configuration from this separate GitHub repository. Secrets must **not** be stored here. Use environment variables for passwords, JWT secrets, and other sensitive values.

## Profiles

Services support at least:

- `dev` – local development
- `docker` – Docker Compose / containerized environment

Profile-specific files will follow the naming pattern:

```text
{application}.yml
{application}-dev.yml
{application}-docker.yml
```

## Planned configuration files

| File | Service |
|---|---|
| `application.yml` | Shared defaults for all services |
| `user-service.yml` | User Service |
| `clinic-service.yml` | Clinic Service |
| `appointment-service.yml` | Appointment Service |
| `ai-service.yml` | AI Service |
| `api-gateway.yml` | API Gateway |
| `discovery-server.yml` | Eureka discovery server |

Placeholder YAML files in this repository are empty stubs for Day 1. Real properties will be added when infrastructure services are implemented.

## Important

- Do not commit real secrets (database passwords, JWT signing keys, API keys).
- Prefer placeholders and document required environment variables in the main repository `.env.example`.
