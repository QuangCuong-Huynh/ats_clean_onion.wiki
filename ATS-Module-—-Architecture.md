
# ATS Module — Architecture README

**Module:** Applicant Tracking System (ATS)  
**Owner:** HRMS Project — Recruiting / Talent Acquisition  
**Purpose:** Complete architecture reference for the ATS module: requirements, layered design, Clean Onion architecture, components, DB design, deployment patterns (container + serverless), data flows, and operational notes.

---

# Summary

This document describes the ATS module architecture end-to-end:

* Domain model and responsibilities (Candidates, Jobs, Applications, Workflows).  
* Clean Onion architecture with separation of layers: Domain → Application → Infrastructure → UI.  
* Single-container deployment with capability for multi-service or serverless expansion.  
* Data persistence strategy (DB first, SSDT or migration support), read/write patterns (CQRS), and integration choices (message bus, eventing).  
* Visualizations: requirement-level mermaid diagrams for each layer, components, and runtime flows.  
* DevOps notes: docker-compose, Kubernetes/Helm sketch, and serverless function examples.

Use this as the single-source reference when designing, implementing, testing, and deploying the ATS.

---

# Architecture & Principles

## Core Principles

1. **Single Responsibility** — each module owns a bounded context (Candidates, Jobs, Applications, Interviews, Notifications).  
2. **Clean Onion Architecture** — domain at the center; application services orchestrate use cases; infrastructure implements persistence, messaging, search, and external systems.  
3. **Layered Separation** — UI → Application → Domain → Infrastructure.  
4. **CQRS & Event Driven** — optional for high-read workloads; domain events propagate via message bus.  
5. **DB-First with SSDT** — schema is source-of-truth; CI/CD handles deployments.  
6. **Test Strategy** — TDD for domain, BDD for features, integration tests for infra.  
7. **Observability** — metrics, distributed tracing, centralized logs.  

---

# High-Level Requirement Diagram

```mermaid
flowchart TD
    Users[Recruiter / Hiring Manager / Candidate] -->|Web UI| ATS_WEB[ATS Web UI]
    Users -->|Mobile| ATS_MOBILE[ATS Mobile]
    ATS_WEB -->|REST| API_GATEWAY[ATS API Gateway]
    ATS_MOBILE --> API_GATEWAY
    API_GATEWAY --> CORE_SVC[ATS Core Services]
    CORE_SVC --> AUTH[Keycloak]
    CORE_SVC --> DB[(ATS Database)]
    CORE_SVC --> SEARCH[Search Service]
    CORE_SVC --> QUEUE[Message Broker]
    CORE_SVC --> NOTIF[Notification Service]
````

---

# Module Breakdown (Bounded Contexts)

* **Candidate Service** — candidate profile, resumes, parsing, duplicate detection
* **Job Service** — job requisition, requirements, openings, approvals
* **Application Service** — candidate applications, statuses, workflow transitions
* **Screening Service** — automated screening rules, scoring, ML inference (optional)
* **Interview Service** — scheduling, calendar integrations (Google/Outlook)
* **Notification Service** — email, SMS, push notifications
* **Search Service** — fast search (Elasticsearch or Azure Cognitive Search)
* **Reporting Service** — aggregated metrics and dashboards (read-models)
* **Adapter Service** — integrations: LinkedIn, jobboards, resume parsers, background-checks

Each bounded context is implemented as a **Clean Onion module**.

---

# Layered Application Diagram

```mermaid
flowchart LR
    UI[API Controllers / UI] --> App[Application Layer - Commands/Queries]
    App --> Domain[Domain Layer - Entities, Value Objects, Domain Services]
    Domain --> Infra[Infrastructure Layer - DB, MQ, Search, Storage, External API]
    Infra --> DB[(MSSQL ATS DB)]
    Infra --> MQ[Message Broker]
    Infra --> Search[(Elastic / Azure Search)]
    Infra --> Blob[(Blob Storage)]
```

---

# Component-level Architecture (Candidate Service example)

```mermaid
flowchart TD
    Client[UI / API Gateway] --> API[Candidate API Controller]
    API --> App[Application Layer - Command & Query Handlers]
    App --> CandidateAggregate[Domain Aggregate Root]
    CandidateAggregate --> Repo[Infrastructure Repository EFCore]
    Repo --> DB[(ATS DB)]
    CandidateAggregate --> Events[Domain Events]
    Events --> MQ[Message Broker]
    API --> FileUpload[Resume Upload Adapter]
    FileUpload --> BlobStorage
```

---

# Database & Schema Overview

**DB Approach:** DB-first with SSDT as source-of-truth. Use .dacpac or migrations in pipeline.

### Entities (high-level)

```mermaid
erDiagram
    CANDIDATE ||--o{ APPLICATION : applies
    JOB ||--o{ APPLICATION : has
    APPLICATION ||--o{ INTERVIEW : schedules
    CANDIDATE ||--o{ RESUME : uploads
    APPLICATION }o--|| STATUS : has
```

### Example Tables

* **Candidates** — id (PK), full_name, email (UQ), phone, linkedin_url, source, created_at, updated_at
* **Resumes** — id, candidate_id (FK), file_blob_url, parsed_json, hash, created_at
* **Jobs** — id, title, department_id, hiring_manager_id, status, posted_date, close_date
* **Applications** — id, candidate_id, job_id, status_id, applied_at, score
* **ApplicationStatus** — id, code, display_name
* **Interviews** — id, application_id, interviewer_id, scheduled_at, location, status
* **ScreeningScores** — id, application_id, rule_id, score, details

### Read Models / Views

* `vw_CandidateSummary` — optimized for recruiter UI
* `vw_ApplicationPipeline` — stage counts per job
* `vw_MonthlyHires` — for reporting

### Index Strategy

* Index on `Candidates.email` (unique)
* Composite index on `Applications(job_id, status_id, applied_at)`
* Full-text or search index on resume parsed text (or push to Elastic)

---

# Data Flow Examples

### 1) New Application Flow

```mermaid
sequenceDiagram
    participant UI
    participant API
    participant CommandHandler
    participant Repo
    participant MQ
    participant Screening
    UI->>API: Submit Application + Resume
    API->>CommandHandler: CreateApplicationCommand
    CommandHandler->>Repo: Save Application + Resume
    Repo->>MQ: Publish ApplicationCreatedEvent
    MQ->>Screening: ApplicationCreatedEvent
    Screening->>MQ: ScreeningCompletedEvent
    MQ->>API: ScreeningCompletedEvent (async) 
```

### 2) Search Flow (Read Model)

```mermaid
flowchart LR
    RecruiterUI --> SearchAPI[Search API]
    SearchAPI --> SearchAdapter
    SearchAdapter --> Elastic[(ElasticSearch)]
    Elastic --> SearchAPI
    SearchAPI --> RecruiterUI
```

---

# Cross-Service Integration & Eventing

* **Message Broker** — RabbitMQ or Kafka for high-throughput/event replay
* **Events** — `CandidateCreated`, `ApplicationCreated`, `ApplicationScreened`, `InterviewScheduled`, `OfferIssued`
* **Event Schema** — versioned JSON with metadata (source-service, timestamp, trace-id)
* **Sagas / Orchestrations** — Durable Functions / Workflow for multi-step processes

---

# Search / Analytics

* **Search Engine** — ElasticSearch or Azure Cognitive Search
* **Analytics / Reporting** — reporting service reads denormalized read-models or uses ETL to separate analytical DB
* **Resume Parsing** — optional service or serverless function; stores parsed JSON and pushes keywords into search index

---

# Observability & Security

* **Tracing** — OpenTelemetry (trace-id propagated)
* **Logging** — structured logs shipped to ELK / Azure Monitor
* **Metrics** — Prometheus + Grafana or Azure Monitor metrics
* **Secrets** — Vault / Azure Key Vault for DB strings and API keys
* **AuthN/AuthZ** — Keycloak; JWT with scopes/roles
* **RBAC** — Recruiter, Hiring Manager, HR Admin, System

---

# Deployment Patterns

## Single-Container Topology

```mermaid
flowchart LR
    Dev[CI/CD] --> Registry[Docker Registry]
    Registry --> Container[ATS Monolithic Container]
    Container --> DB[(Azure SQL / MSSQL)]
    Container --> MQ[Message Broker]
    Client -->|HTTPS| Container
```

### docker-compose (local dev)

```yaml
version: '3.8'
services:
  ats:
    image: myorg/ats:latest
    ports: ["5000:80"]
    environment:
      - ConnectionStrings__DefaultConnection=Server=sqlserver;Database=ats;User Id=sa;Password=...
      - Keycloak__RealmUrl=http://keycloak:8080/realms/ats
  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      SA_PASSWORD: "YourStrong!Password"
      ACCEPT_EULA: "Y"
    volumes:
      - sql_data:/var/opt/mssql
  keycloak:
    image: quay.io/keycloak/keycloak:24.0.4
    command: start-dev
volumes:
  sql_data:
```

## Serverless Capability

Use serverless for burst or specialized tasks:

* Resume Parsing Worker (Blob Trigger)
* Webhook Receivers (HTTP Trigger)
* Scheduled Jobs (Timer Trigger)

---

# CI/CD (TDD, BDD)

```mermaid
graph TD
    PR[Pull Request / Commit] --> CI[GitHub Actions]
    CI --> UnitTests[Unit Tests - TDD]
    CI --> BDDTests[BDD Scenarios - SpecFlow]
    CI --> Static[Static Analysis / SAST]
    CI --> BuildDACPAC[Build SSDT .dacpac]
    BuildDACPAC --> DeployDB[Deploy DB to Staging]
    CI --> BuildImages[Build Docker Images]
    BuildImages --> PushRegistry
    PushRegistry --> DeployContainer
    DeployContainer --> IntegrationTests
    IntegrationTests --> CanaryDeploy
```

**Quality gates:** unit tests, BDD, contract tests, security scans, DB validation, canary promotion

---

# APIs & Contracts (Example)

**Candidate Service Endpoints (REST)**

* `POST /api/v1/candidates` — create candidate (accepts resume upload)
* `GET /api/v1/candidates/{id}` — get candidate details
* `GET /api/v1/candidates?search=...` — search candidates
* `POST /api/v1/candidates/{id}/resumes` — upload resume (triggers parsing)
* `DELETE /api/v1/candidates/{id}` — soft-delete candidate

**Event Contracts (sample)**

`ApplicationCreatedEvent`:

```json
{
  "eventVersion": "1.0",
  "eventType": "ApplicationCreated",
  "eventId": "uuid",
  "occurredAt": "2025-09-30T12:00:00Z",
  "payload": {
    "applicationId": "uuid",
    "candidateId": "uuid",
    "jobId": "uuid",
    "appliedAt": "2025-09-30T11:59:00Z"
  }
}
```

---

# Testing Strategy

* **Unit Tests (TDD)** — domain rules, value objects, aggregate invariants
* **BDD Scenarios** — feature files for workflows (Apply → Screen → Interview → Offer)
* **Contract Tests** — Pact or similar for service-to-service APIs
* **Integration Tests** — docker-compose with DB & queue
* **E2E Tests** — staging with representative data
* **Load Tests** — simulate recruiter load and bulk imports

---

# Security & Compliance Notes

* **PII Handling** — mask or redact logs; encryption at rest; right-to-forget flows
* **Role Scoping** — granular scopes for recruiters vs hiring managers
* **Auditability** — immutable event store and audit tables
* **Penetration Testing** — regular SAST/DAST + manual pentests

---

# Trade-offs / Notes

* **Clean Onion architecture** simplifies single-container deploy, centralizes domain logic
* Multi-service expansion remains feasible without redesigning core domain
* CQRS and event-driven patterns applied selectively
* Serverless reduces ops for burst/async tasks but is stateless

---

# Step-by-step Implementation Roadmap

1. Scaffold services: Candidate, Job, Application, Interview, Notification (Clean Onion template)
2. Define DB schema in SSDT, publish .dacpac to repo
3. Implement Domain with TDD
4. Implement Application Layer & Handlers (CQRS optional)
5. Implement Infrastructure Adapters: DB (EFCore), Read (Dapper), HTTP, Queue
6. Search integration: index resumes & candidate fields
7. Resume Parser: serverless function or container
8. Eventing: define event contracts and message broker setup
9. CI/CD: implement test, BDD, DB deploy, image build, deploy
10. Observability & Security: instrument logs, traces, secrets, IAM

---

# Short Code / Config Examples

### ICandidateRepository (C# interface)

```csharp
public interface ICandidateRepository
{
    Task<Candidate> GetByIdAsync(Guid id);
    Task AddAsync(Candidate candidate);
    Task UpdateAsync(Candidate candidate);
    Task<IEnumerable<Candidate>> SearchAsync(string query, int page, int size);
}
```

### Kubernetes Deployment snippet

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ats-container
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ats
  template:
    metadata:
      labels:
        app: ats
    spec:
      containers:
        - name: ats
          image: myorg/ats:1.0.0
          ports:
            - containerPort: 80
          envFrom:
            - secretRef:
                name: ats-secrets
```

---

# Appendix: Diagrams Index

* High-Level Requirement Diagram
* Layered Service Diagram (Clean Onion)
* Candidate Service Component Diagram
* DB ER Diagram (Candidates, Jobs, Applications, Resumes)
* Sequence diagrams (Application creation, Screening pipeline)
* CI/CD Pipeline with TDD/BDD/DB-first stages

---
