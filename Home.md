Welcome to the ats_clean_onion wiki!
# ISO Technical Documentation – Applicant Tracking System (ATS) Module

## 1. Scope and Purpose

This document specifies the design, functionality, interfaces, and compliance requirements of the **Applicant Tracking System (ATS)** module within the HRMS ERP architecture. The ATS is designed as an independent service and forms part of the HRMS (operational layer) in the three-tier HRIS–HRMS–HCM topology.

---

## 2. Normative References

* ISO/IEC 25010:2011 (System and software quality models)
* ISO/IEC 26514:2008 (Documentation for software user documentation)
* ISO/IEC 42010:2011 (Architecture description)
* ISO 30400:2016 (Human resource management – Vocabulary)
* ISO 30414:2018 (Human capital reporting)

---

## 3. Definitions

* **ATS**: Applicant Tracking System, a subsystem for recruitment management.
* **Candidate Pipeline**: The set of states representing the candidate journey (applied, screening, interview, offer, hire).
* **Job Requisition**: A formal request to fill a position.
* **Integration Hub**: System layer for connecting with external job boards, ERP, and HRMS modules.

---

## 4. Functional Requirements

### 4.1 Core Features

1. **Job Requisition Management**

   * Create, approve, and publish job requisitions.
   * Role-based approval workflow.
2. **Job Posting**

   * Multi-channel publishing (internal portal, job boards, social media).
   * Posting status and analytics.
3. **Candidate Management**

   * Candidate profile creation and resume parsing.
   * Candidate tagging, notes, and document upload.
4. **Candidate Pipeline Tracking**

   * Configurable pipeline stages (screening, interview, offer).
   * Automated stage transitions with notifications.
5. **Interview Scheduling & Feedback**

   * Calendar integration (Outlook, Google).
   * Feedback forms and scoring rubrics.
6. **Offer Management**

   * Offer generation with template support.
   * Digital signature integration.
7. **Reporting & Analytics**

   * Time-to-hire, cost-per-hire metrics.
   * Source effectiveness (referrals, campaigns).

### 4.2 Extended Features

* Bulk candidate imports.
* Candidate communication (email, SMS).
* GDPR-compliant data retention and anonymization.
* API for third-party integration (LinkedIn, Indeed, Glassdoor).

---

## 5. Non-Functional Requirements

* **Performance:** Support up to 10,000 candidate records.
* **Scalability:** Must handle peak loads during recruitment drives.
* **Security:** Integration with IAM service; ensure GDPR compliance.
* **Reliability:** 99.5% uptime SLA.
* **Usability:** Responsive web interface, mobile accessibility.

---

## 6. Architecture Overview

### 6.1 Boundaries & Context

* **Upstream:** Job Requisition initiated from Organization Service (HRIS).
* **Downstream:** Hires feed into Employee Service (HRIS).
* **Integration:** External job boards and email systems.

### 6.2 Components

* **ATS API Gateway**: Exposes REST endpoints.
* **Application Layer**: Use cases for requisition, candidate, interview, offer.
* **Domain Layer**: Candidate entity, Requisition entity, Pipeline aggregate.
* **Infrastructure Layer**: DB repository, external API adapters (job boards, email).

---

## 7. API Contract (Representative Endpoints)

* `POST /requisitions` – Create job requisition.
* `GET /requisitions/{id}` – Get requisition detail.
* `POST /requisitions/{id}/publish` – Publish requisition to channels.
* `POST /candidates` – Create candidate profile.
* `GET /candidates/{id}` – Retrieve candidate details.
* `PATCH /candidates/{id}` – Update candidate.
* `POST /candidates/{id}/advance` – Move candidate to next stage.
* `POST /interviews/schedule` – Schedule interview.
* `POST /offers` – Generate offer.
* `POST /offers/{id}/sign` – Capture digital signature.

---

## 8. Data Model (High-Level)

* **Requisition**: { requisitionId, title, departmentId, status, approverId }
* **Candidate**: { candidateId, name, contactInfo, resumeLink, pipelineStage }
* **Interview**: { interviewId, candidateId, interviewerId, dateTime, feedback }
* **Offer**: { offerId, candidateId, requisitionId, terms, status }

---

## 9. Security & Compliance

* Authentication via IAM Service (OAuth2, SAML).
* Role-based access (Recruiter, Hiring Manager, HR Admin).
* GDPR compliance: Right to be forgotten, data export.
* Data encryption at rest (AES-256) and in transit (TLS 1.2+).

---

## 10. Test Strategy

* **Unit Tests:** For use cases and domain entities.
* **Integration Tests:** ATS API with DB + job board mock.
* **Functional Tests:** Candidate pipeline workflow, offer generation.
* **Compliance Tests:** GDPR anonymization, IAM integration.

---

## 11. Deployment & Operations

* Containerized service (Docker).
* CI/CD pipeline with automated test execution.
* Monitoring: Golden signals (latency, traffic, errors, saturation).
* Logging: Structured logs with correlation IDs.

---

## 12. Risks and Mitigations

* **High traffic peaks** → Use auto-scaling on container orchestration.
* **Integration failures (job boards)** → Implement retry with exponential backoff.
* **Data privacy breaches** → Enforce strict IAM policies and encryption.

---

## 13. Conclusion

The ATS module, as specified above, provides a complete, ISO-aligned subsystem for recruitment management. It functions as an independent, API-driven service within the HRMS operational layer, ensuring modularity, compliance, and scalability for SME-scale deployments.
