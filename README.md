# MindCare – Spring Cloud Config Repository

This repository stores **centralized configuration** for the MindCare Psychiatric Clinic Appointment Management System.

It is consumed by the Spring Cloud Config Server in the main application repository:

- Main app: [AAU-CTBE-SiTE/EAD-project-yostena-girma-ugr-9994-16](https://github.com/AAU-CTBE-SiTE/EAD-project-yostena-girma-ugr-9994-16)
- This config repo: [AAU-CTBE-SiTE/EAD-project-yostena-girma-ugr-9994-16-config](https://github.com/AAU-CTBE-SiTE/EAD-project-yostena-girma-ugr-9994-16-config)

## Purpose

Per the MindCare technical plan, Config Server reads per-service configuration from this separate GitHub repository. Secrets must **not** be stored here. Use environment variables for passwords, JWT secrets, and other sensitive values.

## Profiles

Services support:

- `dev` – local development
- `docker` – Docker Compose / containerized environment

Profile-specific values live in the same YAML file using Spring multi-document separators (`---`) and `spring.config.activate.on-profile`.

## Configuration files

| File | Service |
|---|---|
| `application.yml` | Shared defaults for all Config Clients |
| `discovery-server.yml` | Eureka discovery server |
| `api-gateway.yml` | API Gateway routes, CORS, and Eureka client settings |
| `user-service.yml` | User Service datasource, JPA, JWT placeholders, and seed-admin settings |
| `clinic-service.yml` | Clinic Service datasource, JPA, JWT placeholders, and User Service client settings |
| `appointment-service.yml` | Appointment Service datasource, JPA, JWT placeholders, Clinic/User clients, and payment upload settings |
| `ai-service.yml` | AI Service (placeholders until the AI phase) |
| `config-server.yml` | Present for completeness; Config Server uses local `application.yml` |

## How to verify

After Config Server is running:

```text
http://localhost:8888/api-gateway/dev
http://localhost:8888/discovery-server/dev
http://localhost:8888/application/dev
```

Change a non-secret value in this repository, push, then refresh Config Clients to demonstrate centralized configuration.

## Important

- Do not commit real secrets (database passwords, JWT signing keys, API keys).
- Prefer placeholders and document required environment variables in the main repository `.env.example`.
