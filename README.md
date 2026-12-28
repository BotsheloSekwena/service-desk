# SERVICEDESK
## Enterprise IT Service Management Platform

**Project Type:** Enterprise Full-Stack Application  
**Architecture:** Modular Monolith / Clean Architecture  
**Current Stage:** Phase 1 — Project Foundation

---

## 1. Project Vision

SERVICEDESK is an enterprise IT Service Management (ITSM) platform designed to centralise IT support operations, manage technical incidents, coordinate service requests, monitor service performance and assist IT personnel through AI-powered insights.

The platform aims to improve incident response, service availability, support-team productivity, operational visibility and accountability.

## 2. Target Environment

The initial target is a simulated enterprise organisation with:

- Approximately 1,500 employees.
- Multiple departments and office locations.
- A central IT department.
- Multiple technical support teams.
- Different user permissions and responsibilities.
- Business-critical IT services.

The application will initially operate in a local development environment before being prepared for cloud deployment.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React + TypeScript |
| Styling | Tailwind CSS |
| Backend | ASP.NET Core 10 |
| Database | PostgreSQL |
| ORM | Entity Framework Core |
| Enterprise Authentication | Microsoft Entra ID / OIDC |
| Local Authentication | Development-only authentication |
| AI Provider | Anthropic Claude API |
| Background Processing | .NET Worker Service |
| Containerisation | Docker |
| Observability | OpenTelemetry |
| Version Control | Git + GitHub |
| AI Development | Claude Code and specialised agents |

## 4. Architecture

SERVICEDESK will use a modular monolith with Clean Architecture principles.

Backend projects:

- ServiceDesk.Api
- ServiceDesk.Application
- ServiceDesk.Domain
- ServiceDesk.Infrastructure
- ServiceDesk.AI

The architecture will separate business rules, application workflows, infrastructure integrations and HTTP delivery.

The AI integration will use an application-defined abstraction and an Anthropic-specific implementation.

The frontend will use feature-based organisation.

## 5. Functional Scope

### MVP
- User identity and access management.
- Departments and support teams.
- Incident creation and tracking.
- Incident assignment.
- Incident status and priority management.
- Incident comments and history.
- Employee and technician dashboards.
- Audit logging.

### Subsequent Releases
- Service request management.
- Knowledge management.
- SLA management.
- Problem management.
- Change management.
- Asset and configuration management.
- AI-powered incident intelligence.
- AI knowledge assistant.
- Operational reporting.

## 6. User Roles

- Employee
- Service Desk Agent
- IT Technician
- Service Manager
- Change Approver
- System Administrator

Authorisation will use RBAC and resource-level permissions.

## 7. Authentication

Production authentication will use Microsoft Entra ID through OpenID Connect.

Local development will use an isolated development authentication scheme.

Development authentication must never be enabled in production.

Application permissions will be mapped to trusted identity claims and validated server-side.

## 8. AI Integration

Anthropic Claude API will be the exclusive AI provider.

Planned capabilities:

- Incident classification.
- Priority recommendations.
- Support-team recommendations.
- Incident summarisation.
- Similar incident analysis.
- Knowledge-base assistance using RAG.
- Operational insights.

AI-generated information must remain distinguishable from verified operational data.

AI must not independently approve sensitive infrastructure changes or modify application permissions.

All AI requests must originate from the backend, with credentials protected server-side.

## 9. Security Requirements

- Secure authentication and authorisation.
- Least-privilege access.
- Input validation.
- Secure API endpoints.
- HTTPS.
- Secrets management.
- Rate limiting.
- Audit logging.
- Dependency security checks.
- Protection against common web application vulnerabilities.
- AI data minimisation and prompt-injection safeguards.
- Separation of duties for sensitive approvals.

## 10. Database Foundation

Initial entities:

- User
- Role
- Department
- SupportTeam
- Incident
- IncidentComment
- IncidentAssignment
- ServiceRequest
- ITService
- SLAPolicy
- KnowledgeArticle
- AuditLog
- AIRecommendation

Use UUID identifiers, UTC timestamps and explicit relational constraints.

PostgreSQL will be the target relational database.

## 11. Non-Functional Requirements

- Maintainable modular architecture.
- Reliable transaction handling.
- Measurable API performance.
- Secure data access.
- Structured logging.
- Traceable operational changes.
- Accessible frontend interfaces.
- Automated testing.
- AI output evaluation.
- Deployment reproducibility.

## 12. AI Engineering Methodology

Claude Code will be used throughout development.

Initial specialised agents:

1. Solution Architect
2. Backend Engineer
3. Frontend Engineer
4. QA Engineer
5. Security Engineer
6. Code Reviewer

Human oversight is mandatory for architectural approvals, sensitive changes, security decisions and final acceptance.

Agents must operate within documented responsibilities and permissions.

Their work must be verified through tests, reviews and documented evidence.

## 13. Development Phases

1. Project Foundation
2. Identity and Access Management
3. Core ITSM Functionality
4. Enterprise Service Management
5. Frontend and User Experience
6. AI Integration
7. Infrastructure and Quality
8. Production Readiness and Portfolio Presentation

## 14. Deployment Strategy

Initial development will be local.

Docker will be introduced where it provides a practical benefit, with PostgreSQL as the initial database service.

Cloud deployment will follow once the application has a stable architecture, documented configuration, automated tests and appropriate security controls.

## 15. Definition of Success

SERVICEDESK will be considered a successful portfolio project when it demonstrates:

- A functional enterprise ITSM application.
- Well-defined software architecture.
- Secure identity and access management.
- Reliable incident management workflows.
- Meaningful AI-assisted functionality.
- Automated testing and quality controls.
- Reproducible deployment.
- Clear technical documentation.
- Demonstrable and evaluated AI-assisted engineering practices.
