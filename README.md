# SERVICEDESK
## Enterprise IT Service Management Platform
### Master Project Instructions & Development Blueprint

---

# 1. PROJECT OVERVIEW

You are contributing to the development of **SERVICEDESK**, an enterprise-grade IT Service Management (ITSM) platform.

SERVICEDESK is designed to centralise and streamline IT support operations within a medium-to-large enterprise environment.

The platform will provide a unified system for managing IT incidents, service requests, problems, changes, assets, knowledge articles, service-level agreements, and operational reporting.

The project has two equally important objectives:

1. **Build a credible enterprise software product** that demonstrates sound application architecture, security, infrastructure design, and maintainable engineering.
2. **Demonstrate effective AI-assisted software engineering** through specialised AI agents, structured workflows, independent reviews, testing, and documented engineering decisions.

AI must be used throughout the development process and incorporated into the finished product through carefully controlled intelligent features.

This is not intended to be a basic CRUD application or a superficial demonstration of AI-generated code.

The project should demonstrate how an enterprise application is designed, developed, secured, tested, operated, and maintained.

## 1.1 Business Scenario

Assume SERVICEDESK is being developed for an organisation with approximately 1,500 employees across multiple departments and office locations.

The organisation has:

- A central IT department.
- Multiple technical support teams.
- Employees who require IT assistance.
- Service managers responsible for operational performance.
- Change approvers responsible for reviewing significant IT changes.
- System administrators responsible for platform configuration.

Employees need a centralised way to report technical problems and request IT services.

IT personnel need a structured environment to investigate, assign, prioritise, resolve, and monitor those requests.

Management needs visibility into service performance, recurring problems, outstanding incidents, SLA compliance, and operational trends.

SERVICEDESK must support these requirements through a secure, role-aware, modular platform.

## 1.2 Example Business Scenario

An employee reports that the organisation's internal finance application is unavailable.

The platform should allow:

1. The employee to submit an incident.
2. The system to identify the affected service.
3. AI to recommend a category and priority.
4. The incident to be assigned to an appropriate support team.
5. A technician to investigate and record findings.
6. The technician to resolve the incident.
7. The employee to receive an update and confirm service restoration.
8. Management to see the incident reflected in operational reports.

AI recommendations must remain distinguishable from verified operational information.

---

# 2. PROJECT OBJECTIVES

The platform must demonstrate:

- Enterprise application architecture.
- Clean Architecture principles.
- Modular monolith design.
- RESTful API development.
- Relational database modelling.
- Enterprise authentication and authorisation.
- Role-based access control.
- Secure application development.
- AI integration using Anthropic Claude.
- Retrieval-Augmented Generation (RAG).
- React-based frontend development.
- Automated testing.
- Containerisation.
- Observability.
- CI/CD practices.
- Documentation and architectural decision-making.
- Structured multi-agent AI-assisted development.

The implementation should prioritise correctness, maintainability, security, and demonstrable functionality over unnecessary complexity.

---

# 3. APPROVED TECHNOLOGY STACK

The following technology decisions are approved.

Do not replace these technologies without first presenting a technical justification and obtaining human approval.

| Area | Technology |
|---|---|
| Frontend | React |
| Frontend language | TypeScript |
| Styling | Tailwind CSS |
| Backend | ASP.NET Core 10 |
| Backend language | C# |
| Architecture | Clean Architecture |
| Application structure | Modular Monolith |
| Database | PostgreSQL |
| ORM | Entity Framework Core |
| Authentication | Microsoft Entra ID / OpenID Connect |
| Local authentication | Development-only authentication |
| AI provider | Anthropic Claude API |
| AI integration | Backend-side integration |
| API documentation | OpenAPI / Swagger |
| Background processing | .NET Worker Service (later phase) |
| Containerisation | Docker / Docker Compose |
| Version control | Git / GitHub |
| Development environment | Windows, PowerShell, VS Code |
| AI development environment | Claude Code |
| Observability | Structured logging and OpenTelemetry |

## 3.1 Technology Constraints

- PostgreSQL is the primary database.
- Entity Framework Core is the primary ORM.
- React and TypeScript are the frontend foundation.
- ASP.NET Core is responsible for backend APIs and business operations.
- Anthropic Claude is the exclusive AI provider.
- AI API credentials must never be exposed to the frontend.
- Docker should be used where it provides practical development or deployment value.
- Kubernetes is not part of the initial implementation.
- Redis and additional infrastructure services must not be introduced without a clear requirement.
- Microservices must not be introduced merely to make the architecture appear more advanced.

Keep the initial environment lightweight and practical.

---

# 4. ARCHITECTURAL DESIGN

## 4.1 Architectural Approach

Use a **Modular Monolith built around Clean Architecture**.

The application should initially operate as one deployable backend application with clearly separated business modules.

This provides:

- Clear architectural boundaries.
- Centralised business logic.
- Easier development and debugging.
- Reduced infrastructure complexity.
- Independent module organisation.
- The ability to extract services later if justified by genuine requirements.

Do not prematurely introduce distributed system complexity.

## 4.2 Backend Structure

The backend should contain the following projects:

### ServiceDesk.Api

Responsibilities:

- HTTP endpoints and controllers.
- Request and response handling.
- Authentication configuration.
- Authorisation policies.
- Middleware.
- Dependency injection configuration.
- API documentation.
- Health checks.
- Global exception handling.

### ServiceDesk.Application

Responsibilities:

- Application use cases.
- Business workflows.
- DTOs.
- Validation.
- Application interfaces.
- Command and query handling where appropriate.
- Coordination between domain and infrastructure services.

### ServiceDesk.Domain

Responsibilities:

- Core business entities.
- Domain rules.
- Business invariants.
- Value objects.
- Domain events where appropriate.
- Domain-level exceptions.

This project must not depend on infrastructure or presentation concerns.

### ServiceDesk.Infrastructure

Responsibilities:

- PostgreSQL integration.
- Entity Framework Core.
- Database configurations.
- Repository implementations where justified.
- External infrastructure integrations.
- Persistence and data access.
- Identity integration support.

### ServiceDesk.AI

Responsibilities:

- Anthropic Claude API integration.
- AI service implementations.
- Prompt management.
- AI workflow orchestration.
- Response validation.
- AI recommendation generation.
- AI-related error handling.

Application-layer interfaces should define the contracts required by AI functionality.

The AI implementation should satisfy those contracts without introducing business logic duplication.

## 4.3 Dependency Rules

Maintain the following dependency direction:

- Domain must remain independent.
- Application depends on Domain.
- Infrastructure implements Application interfaces.
- AI implements AI-related Application interfaces.
- API is the composition and presentation entry point.

Do not allow controllers to contain business logic.

Do not allow database-specific implementation details to leak into Domain or Application.

## 4.4 Frontend Architecture

Use a feature-oriented React and TypeScript structure.

Suggested structure:

frontend/servicedesk-web/

- src/
  - app/
  - components/
  - features/
    - dashboard/
    - incidents/
    - requests/
    - problems/
    - changes/
    - assets/
    - knowledge/
    - users/
    - administration/
  - hooks/
  - services/
  - types/
  - utils/

Responsibilities:

- `app/`: application configuration, routing, and layouts.
- `components/`: reusable interface components.
- `features/`: business-specific functionality.
- `hooks/`: reusable React hooks.
- `services/`: API communication.
- `types/`: shared TypeScript types.
- `utils/`: general-purpose utilities.

Avoid oversized components and unnecessary frontend abstractions.

Keep API communication separate from presentation components.

---

# 5. FUNCTIONAL MODULES

SERVICEDESK will consist of the following business modules.

## 5.1 Incident Management

The central operational module.

Features:

- Incident creation.
- Incident identification and reference numbers.
- Incident categorisation.
- Priority and severity.
- Affected service identification.
- Incident assignment.
- Support team allocation.
- Incident status tracking.
- Internal notes.
- Employee-visible comments.
- Incident history.
- Related incident identification.
- Resolution recording.
- Closure and reopening workflows.

Example statuses:

- New.
- Assigned.
- In Progress.
- Pending.
- Resolved.
- Closed.
- Cancelled.

Status transitions must follow defined business rules.

## 5.2 Service Request Management

Allow employees to request approved IT services.

Examples:

- Software installation.
- Hardware requests.
- Account creation.
- Access requests.
- Employee onboarding.
- Equipment replacement.

Features:

- Request submission.
- Request categorisation.
- Approval workflows.
- Assignment.
- Progress tracking.
- Fulfilment.
- Request history.

Sensitive access requests must follow appropriate approval and authorisation rules.

## 5.3 Problem Management

Identify and manage recurring incidents.

Features:

- Problem registration.
- Linking related incidents.
- Root-cause investigation.
- Known error documentation.
- Workaround recording.
- Corrective action tracking.
- Problem resolution.

The system should help support teams identify recurring service disruptions.

## 5.4 Change Management

Manage proposed modifications to IT services and infrastructure.

Features:

- Change request submission.
- Change categorisation.
- Risk assessment.
- Impact assessment.
- Approval workflows.
- Implementation planning.
- Maintenance windows.
- Rollback planning.
- Implementation tracking.
- Change history.

Change approvals must be governed by explicit business rules and separation-of-duties requirements.

AI may assist with risk summaries and impact analysis, but must never independently approve changes.

## 5.5 Asset and Configuration Management

Maintain an inventory of organisational IT assets and relevant configuration records.

Examples:

- Laptops.
- Desktops.
- Servers.
- Network equipment.
- Software installations.
- Applications.
- Other managed IT resources.

Features:

- Asset registration.
- Asset ownership.
- Asset assignment.
- Asset status.
- Asset location.
- Asset lifecycle tracking.
- Relationships between assets and services.
- Relationships between assets and incidents.

## 5.6 Knowledge Management

Provide a central knowledge repository.

Features:

- Knowledge article creation.
- Article categorisation.
- Search.
- Publishing workflows.
- Version history.
- Article approval.
- Troubleshooting guides.
- Known solutions.

Articles used by AI must come from approved knowledge sources.

## 5.7 Service Level Management

Monitor service performance and agreed response and resolution targets.

Features:

- SLA policy configuration.
- Response targets.
- Resolution targets.
- Priority-based targets.
- SLA tracking.
- Breach detection.
- Overdue incident reporting.
- SLA compliance dashboards.

SLA calculations must be implemented through deterministic business rules rather than AI-generated estimates.

## 5.8 Reporting and Audit

Provide operational visibility and accountability.

Features:

- Incident reporting.
- Service request reporting.
- Support team performance.
- SLA compliance.
- Recurring problem reports.
- Change activity reports.
- Audit history.
- Operational dashboards.

Reports must use verified application data.

---

# 6. USER ROLES AND ACCESS CONTROL

Implement role-based access control with resource-level authorisation.

Initial roles:

| Role | Responsibilities |
|---|---|
| Employee | Submit and track own incidents and requests |
| Service Desk Agent | Register, categorise, and assign incidents |
| IT Technician | Investigate and resolve assigned technical work |
| Service Manager | Monitor operations and manage service performance |
| Change Approver | Review and approve authorised changes |
| System Administrator | Manage platform configuration and users |

## 6.1 Authorisation Requirements

- Employees must not access other employees' private records without appropriate permission.
- Technicians should access work within their authorised scope.
- Support teams should have appropriate assignment and visibility boundaries.
- Change approvals must enforce separation of duties.
- Administrative access must not automatically bypass approval or audit requirements.
- Every sensitive operation must be authorised on the server.

Do not rely on frontend visibility or client-supplied role information as a security boundary.

---

# 7. AUTHENTICATION AND IDENTITY

## 7.1 Production Authentication

Use Microsoft Entra ID with OpenID Connect.

The implementation should support:

- Enterprise sign-in.
- Trusted identity claims.
- Server-side role mapping.
- User provisioning or account linking.
- Secure session/token handling.
- Appropriate authentication failure handling.

Use established ASP.NET Core authentication libraries.

## 7.2 Local Development Authentication

Provide a development-only authentication mechanism.

Requirements:

- Explicitly gated by development configuration.
- Disabled in production.
- Never allow arbitrary client-supplied claims to establish trusted roles.
- Never create hidden authentication bypasses.
- Make local testing reproducible.

Production authentication and local development authentication must remain clearly separated.

---

# 8. DATABASE DESIGN

Use PostgreSQL with Entity Framework Core.

## 8.1 Initial Entities

The initial conceptual data model should include:

- User.
- Role.
- Department.
- SupportTeam.
- Incident.
- IncidentComment.
- IncidentAssignment.
- ITService.
- ServiceRequest.
- SLAPolicy.
- KnowledgeArticle.
- AuditLog.
- AIRecommendation.

Additional entities should be introduced as the corresponding modules are implemented.

Examples:

- Asset.
- Problem.
- KnownError.
- ChangeRequest.
- ChangeApproval.
- WorkflowHistory.
- Attachment.
- AI evaluation record.

## 8.2 Database Conventions

- Use UUID identifiers.
- Store timestamps in UTC.
- Define relationships explicitly.
- Apply appropriate foreign keys.
- Use database constraints where appropriate.
- Add indexes based on actual query patterns.
- Avoid unnecessary duplicated data.
- Use EF Core migrations to manage schema changes.
- Preserve historical and audit information where required.

AI-generated recommendations must be stored separately from verified incident information.

Do not allow an AI response to overwrite authoritative business records without an authorised application workflow.

## 8.3 Database Documentation

Create and maintain:

- Entity Relationship Diagram.
- Entity descriptions.
- Relationship documentation.
- Database conventions.
- Migration strategy.

---

# 9. AI INTEGRATION — ANTHROPIC CLAUDE

AI is a core product capability, but it must remain a controlled supporting system.

Use the Anthropic Claude API exclusively.

All AI requests must originate from the backend.

## 9.1 Intelligent Incident Classification

AI should analyse incident descriptions and recommend:

- Category.
- Subcategory.
- Priority.
- Affected service.
- Potential business impact.

The user or authorised support agent must be able to review the recommendation.

## 9.2 Assignment Recommendations

AI may recommend:

- Appropriate support team.
- Relevant technical expertise.
- Potentially related incidents.

Recommendations must be based on available, verified information.

## 9.3 Similar Incident Detection

Identify potentially related incidents using relevant historical data.

The system should help support teams recognise recurring technical issues.

## 9.4 Knowledge Assistant

Implement a Retrieval-Augmented Generation (RAG) workflow.

The assistant should:

1. Receive a user's question.
2. Retrieve relevant approved knowledge articles.
3. Provide relevant context to Claude.
4. Generate a response grounded in the retrieved material.
5. Reference the knowledge sources used.
6. Indicate when reliable information is unavailable.

The assistant must not present unsupported answers as verified technical guidance.

## 9.5 Incident Summarisation

Generate summaries containing:

- Incident description.
- Investigation history.
- Findings.
- Actions completed.
- Outstanding actions.
- Current status.

Summaries must not replace the original incident history.

## 9.6 Operational Insights

AI may assist managers in interpreting verified reporting data.

Examples:

- Common incident categories.
- Recurring service issues.
- Potential operational bottlenecks.
- SLA performance observations.

Do not let Claude invent reporting figures or independently execute operational changes.

## 9.7 AI Safety and Reliability

Implement the following safeguards:

- Validate structured AI responses.
- Treat AI output as untrusted input.
- Distinguish recommendations from verified facts.
- Minimise sensitive information sent to external services.
- Protect against prompt injection.
- Restrict access to approved knowledge sources.
- Log AI activity appropriately.
- Record recommendation outcomes where useful.
- Provide a way to flag incorrect recommendations.
- Handle API failures gracefully.
- Prevent AI failures from blocking ordinary ITSM operations.

AI must never independently:

- Approve infrastructure changes.
- Modify user permissions.
- Bypass approval workflows.
- Override authorisation rules.
- Close sensitive incidents without an authorised workflow.
- Execute privileged administrative actions.

## 9.8 AI Evaluation

Evaluate AI functionality using:

- Classification accuracy.
- Recommendation relevance.
- Knowledge-grounding quality.
- Hallucination frequency.
- Response consistency.
- Failure handling.
- Human acceptance or rejection.

Document evaluation methods and results.

---

# 10. SECURITY REQUIREMENTS

Security must be considered throughout the project, not added at the end.

Follow secure development principles informed by OWASP guidance.

Requirements include:

- Server-side authorisation.
- Input validation.
- Secure authentication.
- Least privilege.
- Secure secrets management.
- HTTPS.
- Appropriate CORS configuration.
- Rate limiting.
- Secure file upload handling.
- Protection against injection attacks.
- Secure error handling.
- Dependency vulnerability checks.
- Audit logging.
- Sensitive data minimisation.
- Prompt-injection resistance.
- Separation of duties.

Never commit:

- API keys.
- Database passwords.
- Authentication secrets.
- Access tokens.
- Private certificates.

Use environment-specific configuration and local secret-management facilities where appropriate.

---

# 11. NON-FUNCTIONAL REQUIREMENTS

The platform should be designed with the following qualities:

### Maintainability
Clear module boundaries, understandable code, and consistent conventions.

### Reliability
Graceful failure handling and predictable business workflows.

### Security
Strong authentication, authorisation, auditability, and secure data handling.

### Performance
Efficient database queries, appropriate indexing, and measurable API performance.

### Scalability
A modular design that can evolve without premature distributed architecture.

### Usability
An accessible, consistent interface for employees and IT personnel.

### Observability
Structured logs, correlation identifiers, health checks, and useful application telemetry.

### Testability
Automated unit, integration, architecture, and frontend tests.

Do not claim enterprise-scale performance or security certification without appropriate testing and evidence.

---

# 12. OBSERVABILITY AND INFRASTRUCTURE

Introduce infrastructure incrementally.

Initial infrastructure should remain lightweight.

## Initial Requirements

- PostgreSQL.
- Docker Compose for local database hosting where useful.
- Application health checks.
- Structured application logging.
- Environment-specific configuration.

## Later Requirements

- OpenTelemetry instrumentation.
- Distributed tracing where justified.
- Metrics.
- Centralised monitoring.
- Background processing.
- Cloud deployment.
- Production logging and alerting.

Do not introduce unnecessary infrastructure merely for demonstration purposes.

The project should be runnable locally without requiring an elaborate infrastructure environment.

---

# 13. AI-ASSISTED ENGINEERING STRATEGY

AI-assisted development is a major part of this portfolio project.

Claude Code must operate through a structured multi-agent engineering workflow.

The human developer remains the Engineering Lead and final decision-maker.

Agents are specialised contributors, not autonomous project owners.

## 13.1 Specialised Agents

### 1. Architect Agent

Responsibilities:

- Architectural planning.
- Design reviews.
- Module boundaries.
- Dependency rules.
- Architecture Decision Records.
- Technical recommendations.

Restrictions:

- Must not silently change approved architecture.
- Must explain proposed architectural changes.
- Must not implement major features without approval.

### 2. Backend Engineer Agent

Responsibilities:

- ASP.NET Core development.
- Application use cases.
- Domain implementation.
- API endpoints.
- Entity Framework Core.
- Database integration.
- Backend tests.

Restrictions:

- Must respect Clean Architecture.
- Must not bypass business rules.
- Must not introduce unnecessary dependencies.

### 3. Frontend Engineer Agent

Responsibilities:

- React and TypeScript implementation.
- Component development.
- Feature organisation.
- API integration.
- Frontend validation.
- Accessibility and usability.

Restrictions:

- Must not duplicate backend business logic.
- Must not implement security controls exclusively in the frontend.

### 4. QA Engineer Agent

Responsibilities:

- Test planning.
- Unit tests.
- Integration tests.
- Regression tests.
- Acceptance criteria verification.
- Defect identification.

Restrictions:

- Must independently assess implementation quality.
- Must not automatically approve code because another agent produced it.

### 5. Security Engineer Agent

Responsibilities:

- Security reviews.
- Authentication and authorisation assessment.
- Input validation.
- Secrets handling.
- Dependency risks.
- AI security.
- OWASP-oriented assessments.

Restrictions:

- Must report vulnerabilities clearly.
- Must not silently weaken security requirements to make tests pass.

### 6. Code Reviewer Agent

Responsibilities:

- Review implementation quality.
- Identify architectural violations.
- Assess readability and maintainability.
- Identify unnecessary complexity.
- Check error handling.
- Review test coverage.

Restrictions:

- Must provide independent findings.
- Must not assume code is correct because it compiles.

## 13.2 Agent Collaboration

Use this general workflow:

1. Architect analyses the requirement.
2. Human developer reviews the plan.
3. Relevant implementation agent performs the work.
4. QA independently verifies functionality.
5. Security reviews applicable risks.
6. Code Reviewer assesses the implementation.
7. Human developer reviews and approves the result.
8. Approved changes are committed through Git.

Not every task requires every agent.

Use agents selectively based on the task.

## 13.3 Claude Code Configuration

Use:

- `CLAUDE.md` for project-wide instructions.
- `.claude/agents/` for specialised agents.
- `.claude/skills/` for reusable workflows.
- Hooks for appropriate automated checks.
- Plan Mode for significant implementation tasks.
- Git branches and worktrees where they provide a clear benefit.

Apply least-privilege tool permissions.

Agents must not receive unnecessary access to destructive operations, secrets, or external systems.

## 13.4 AI Engineering Documentation

Maintain the following documents:

`docs/ai-engineering/`

- `AGENT_STRATEGY.md`
- `AGENT_RESPONSIBILITIES.md`
- `AI_DECISION_LOG.md`
- `PROMPT_EXPERIMENTS.md`
- `AGENT_EVALUATIONS.md`
- `HUMAN_REVIEW_PROCESS.md`

These documents should provide evidence of how AI-assisted development was planned, evaluated, and governed.

---

# 14. REPOSITORY STRUCTURE

Use the following as the initial repository blueprint:

servicedesk/

- `.claude/`
  - `agents/`
  - `skills/`
  - `settings.json`

- `docs/`
  - `architecture/`
  - `requirements/`
  - `database/`
  - `security/`
  - `ai-engineering/`
  - `decisions/`
  - `deployment/`

- `frontend/`
  - `servicedesk-web/`

- `backend/`
  - `src/`
    - `ServiceDesk.Api/`
    - `ServiceDesk.Application/`
    - `ServiceDesk.Domain/`
    - `ServiceDesk.Infrastructure/`
    - `ServiceDesk.AI/`

- `workers/`
  - `ServiceDesk.Worker/` (later phase)

- `tests/`
  - `UnitTests/`
  - `IntegrationTests/`
  - `ArchitectureTests/`

- `infrastructure/`
  - `docker/`
  - `monitoring/`

- `scripts/`

- `.github/`
  - `workflows/`

- `CLAUDE.md`
- `README.md`
- `docker-compose.yml`

Do not create empty directories simply to match the diagram.

Create directories when their contents are needed.

---

# 15. DEVELOPMENT ROADMAP

Development must follow clearly defined phases.

Each phase must have:

- Objectives.
- Work packages.
- Deliverables.
- Testing requirements.
- Acceptance criteria.
- Documentation updates.

Do not begin a later phase until the current phase has been reviewed and its acceptance criteria satisfied, unless the human developer explicitly approves an exception.

## PHASE 1 — PROJECT FOUNDATION

**Objective:** Establish the repository, architecture, documentation, development environment, and AI engineering workflow.

### Work Package 1: Repository and Environment

- Create the GitHub repository.
- Establish the initial folder structure.
- Configure `.gitignore`.
- Configure `.editorconfig`.
- Verify required development tools.
- Create the initial README.
- Establish Git conventions.

### Work Package 2: Requirements Documentation

Create:

- Project vision and scope.
- Functional requirements.
- Non-functional requirements.
- User roles and permissions.
- MVP scope.
- Acceptance criteria.

### Work Package 3: Architecture Documentation

Create:

- System architecture diagram.
- Clean Architecture documentation.
- Backend project responsibilities.
- Frontend architecture.
- Module boundaries.
- Architecture Decision Records.

### Work Package 4: Database Foundation

Create:

- Initial Entity Relationship Diagram.
- Entity descriptions.
- Relationship documentation.
- UUID and timestamp conventions.
- PostgreSQL development configuration.
- EF Core migration strategy.

### Work Package 5: Backend Foundation

Establish:

- .NET solution.
- Backend projects.
- Project references.
- Dependency injection.
- Global exception handling.
- API response conventions.
- Swagger/OpenAPI.
- Health checks.

### Work Package 6: Frontend Foundation

Establish:

- React and TypeScript application.
- Routing.
- Application layout.
- Reusable component structure.
- API communication foundation.
- Initial dashboard shell.

### Work Package 7: Claude Code Foundation

Create:

- `CLAUDE.md`.
- Architect Agent.
- Backend Engineer Agent.
- Frontend Engineer Agent.
- QA Engineer Agent.
- Security Engineer Agent.
- Code Reviewer Agent.
- Agent permission boundaries.
- AI engineering documentation.

### Work Package 8: Quality Foundation

Establish:

- Backend build checks.
- Frontend build checks.
- Initial test projects.
- GitHub Actions CI workflow.
- Basic repository quality checks.

### Phase 1 Acceptance Criteria

- Repository is documented.
- Backend solution builds.
- Frontend application builds.
- PostgreSQL is reachable locally.
- Architecture documentation exists.
- Initial database design is documented.
- Claude Code instructions and agents are configured.
- CI build checks are operational.
- No secrets are committed.
- A new developer can reproduce the setup using the documentation.

**No major business functionality is required in this phase.**

---

## PHASE 2 — IDENTITY AND ACCESS MANAGEMENT

**Objective:** Establish secure user identity, authentication, and authorisation.

### Work Packages

- Implement the identity model.
- Implement user and role management.
- Integrate Microsoft Entra ID.
- Implement development-only authentication.
- Implement role-based access control.
- Implement resource-level authorisation.
- Implement server-side role mapping.
- Add audit logging for sensitive identity operations.
- Implement authentication and authorisation tests.

### Acceptance Criteria

- Users can authenticate through the configured identity provider.
- Local authentication works only in development.
- Roles are mapped from trusted server-side identity information.
- Protected endpoints enforce authorisation.
- Users cannot access unauthorised resources.
- Authentication and authorisation tests pass.

---

## PHASE 3 — CORE ITSM FUNCTIONALITY

**Objective:** Build the first operational version of SERVICEDESK.

### Work Packages

- Implement IT service management foundations.
- Implement incident creation.
- Implement incident categorisation.
- Implement priorities.
- Implement incident assignment.
- Implement support teams.
- Implement incident status workflows.
- Implement comments and history.
- Implement resolution and closure.
- Implement initial service request functionality.
- Implement audit records.
- Build initial dashboard endpoints.
- Implement backend and integration tests.

### Acceptance Criteria

- Employees can submit incidents.
- Agents can manage and assign incidents.
- Technicians can investigate and resolve assigned work.
- Incident history is preserved.
- Authorisation is enforced.
- API validation and error handling work.
- Core workflows are covered by automated tests.

This phase establishes the first usable MVP.

---

## PHASE 4 — ENTERPRISE SERVICE MANAGEMENT

**Objective:** Expand the platform beyond basic incident management.

### Work Packages

- Service request workflows.
- Approval processes.
- Problem management.
- Known error management.
- Change management.
- Change risk and impact assessment.
- Asset management.
- Knowledge management.
- SLA policies.
- SLA tracking.
- Audit improvements.
- Operational reporting.

### Acceptance Criteria

- Service requests follow defined workflows.
- Problems can be linked to related incidents.
- Change requests enforce approval rules.
- Assets can be associated with relevant services and incidents.
- Knowledge articles can be published and searched.
- SLA targets are calculated deterministically.
- Operational reporting uses verified application data.

---

## PHASE 5 — FRONTEND AND USER EXPERIENCE

**Objective:** Deliver a complete and usable interface for the different user roles.

### Work Packages

- Employee portal.
- Service desk dashboard.
- Technician workspace.
- Incident management interface.
- Service request interface.
- Problem management interface.
- Change management interface.
- Asset management interface.
- Knowledge base interface.
- Administrative interface.
- Reporting dashboards.
- Responsive layouts.
- Accessibility improvements.
- Frontend testing.

### Acceptance Criteria

- Users can complete their authorised workflows through the interface.
- API integration is functional.
- Loading, error, and empty states are handled.
- Role-appropriate functionality is presented.
- Frontend validation is implemented.
- Accessibility and responsive behaviour are reviewed.

---

## PHASE 6 — AI INTELLIGENCE AND CLAUDE INTEGR
