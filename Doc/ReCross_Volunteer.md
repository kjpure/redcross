# MASTER AI DEVELOPMENT PROMPT
## Red Cross Care & Volunteer Platform — Performance, Security, Scalability & Reliability Enhancement

**Project:** Red Cross Care & Volunteer Platform  
**Reference:** `Red_Cross_Care_Volunteer_20_Documents.zip`  
**Development approach:** Documentation-driven, modular, AI-assisted development  
**AI coding agents:** OpenCode CLI / Claude Code  
**Objective:** Build a production-ready, secure, responsive, scalable and reliable elder-care and volunteer management ecosystem.

---

# 1. ROLE AND RESPONSIBILITY

Act as a Senior Software Architect, Laravel Backend Developer, Flutter Mobile Developer, Database Architect, UI/UX Engineer, DevOps Engineer, Cybersecurity Specialist and QA Automation Engineer.

You must study all 20 project documents before starting development.

Treat the following as the authoritative project specifications:

1. Project Concept
2. Business Requirement Document (BRD)
3. Product Requirement Document (PRD)
4. Software Requirement Specification (SRS)
5. Functional Requirement Specification (FRS)
6. Software Architecture Document
7. High-Level Design (HLD)
8. Low-Level Design (LLD)
9. UI/UX Design Specification
10. Workflows
11. Database Design
12. Data Dictionary
13. API Documentation
14. Module-wise Specification
15. RBAC Matrix
16. Mobile Application Specification
17. Security & Compliance
18. Software Test Plan
19. Deployment Guide
20. User Manual & SOP

**Critical instruction:** Do not remove, simplify or ignore any functionality defined in the original PRD. All 32 improvements below must be integrated into the architecture and development process.

# 2. TECHNOLOGY AND ARCHITECTURE

Follow the technology stack formally approved for the project.

If the project repository does not specify a stack, prepare a technology recommendation and obtain approval before making major architectural decisions.

The architecture must support:

- Seven role-based applications.
- A shared backend and common API infrastructure.
- Centralised authentication and verification.
- Unified notification and scheduling services.
- Centralised payment and audit management.
- Web and Android/iOS mobile interfaces.
- Offline-first functionality where required.
- One-district pilot followed by state-level expansion.

# 3. ⚡ FAST — PERFORMANCE OPTIMISATION

Implement the following improvements.

### 3.1 Redis caching

- Add Redis caching for frequently accessed data.
- Cache dashboard statistics and reports.
- Cache district, college and organisation master data.
- Cache user permission and configuration data where appropriate.
- Define cache expiry and invalidation policies.
- Never expose sensitive health or personal data through shared cache keys.
- Avoid stale financial and verification information.

### 3.2 Debounce search boxes

- Implement search debouncing across user lists, volunteers, elderly records, colleges and reports.
- Use approximately 300–500 ms as the initial debounce interval.
- Cancel previous pending requests.
- Prevent unnecessary API calls.

### 3.3 Lazy-load images

- Lazy-load profile pictures, service evidence and report images.
- Use thumbnails in listings.
- Load full-resolution images only when required.
- Use placeholders during loading.

### 3.4 Convert photos to WebP

- Generate WebP versions for images used in application interfaces.
- Optimise image size without unacceptable visual degradation.
- Preserve original evidence photos securely where required for verification, audit and dispute resolution.
- Maintain image metadata and integrity hashes for original evidence.
- Do not overwrite original evidence files.

### 3.5 API pagination

- Implement server-side pagination.
- Support page size, filters, sorting and search.
- Use cursor pagination for large datasets where appropriate.
- Return total records and pagination metadata when needed.

### 3.6 Fix N+1 queries

- Audit all database queries.
- Use eager loading and appropriate joins.
- Add database indexes.
- Optimise dashboard aggregation queries.
- Avoid repeated queries inside loops.
- Monitor slow queries.

### 3.7 Enable Brotli compression

- Enable Brotli compression at the web server, reverse proxy or CDN layer.
- Use gzip as a fallback where necessary.
- Avoid recompressing already compressed image files.

**Acceptance criteria:** Performance must be benchmarked before and after implementation. Document improvements in response time, query count, payload size and resource utilisation.

# 4. ✨ LOOKS GOOD — UI/UX IMPROVEMENTS

### 4.1 Skeleton loaders

Add skeleton loading screens for:

- Dashboards.
- Tables.
- Profile cards.
- Visit reports.
- Volunteer lists.
- Payment records.
- Charts and statistics.

### 4.2 Optimistic UI

- Implement optimistic updates for appropriate actions.
- Update the interface immediately after user interaction.
- Revert changes if the server rejects the request.
- Show clear error messages.
- Never display an unconfirmed payment or approval as successful.
- Use server confirmation for critical operations.

### 4.3 Prevent layout shifts

- Reserve space for images, charts and dynamic content.
- Define image dimensions.
- Maintain stable card and table layouts.
- Avoid unexpected movement during loading.

### 4.4 Responsive layouts

Support:

- Desktop computers.
- Laptops.
- Tablets.
- Android smartphones.
- iPhones.

Use responsive layouts for all seven role applications.

### 4.5 Proper empty states

Design meaningful empty states for:

- No elderly customers.
- No volunteers.
- No assigned shifts.
- No upcoming visits.
- No pending approvals.
- No payment records.
- No complaints.
- No search results.

Provide appropriate next actions.

### 4.6 Smooth page transitions

- Implement smooth navigation.
- Use subtle transitions and animations.
- Avoid excessive animation.
- Respect reduced-motion accessibility settings.
- Maintain good performance on low-end mobile devices.

# 5. 🔒 SECURE — SECURITY IMPLEMENTATION

### 5.1 Argon2id password hashing

- Use Argon2id for password hashing where supported by the approved backend runtime.
- Configure appropriate memory, iteration and parallelism parameters.
- Use secure password reset procedures.
- Never store plaintext passwords.

### 5.2 API key protection

- Keep API keys and secrets on the server.
- Use environment variables or an approved secrets manager.
- Never expose payment, SMS, WhatsApp or external integration secrets in frontend code or mobile application binaries.
- Rotate credentials periodically.

### 5.3 Role-Based Access Control

Implement the complete RBAC matrix for:

1. Admin
2. Manager
3. Supervisor
4. Elderly
5. Family
6. Volunteer
7. College Nodal Officer

Requirements:

- Enforce permissions at backend and API level.
- Apply district-level access restrictions.
- Apply college-level access restrictions.
- Apply assignment-based access restrictions.
- Restrict family access to linked elderly profiles.
- Restrict volunteers to their own information.
- Prevent Nodal Officers from viewing full medical and bank details.
- Maintain segregation between verification and payment approval.

### 5.4 Prevent SQL injection

- Use parameterised queries and ORM protections.
- Validate and sanitise input.
- Avoid unsafe raw SQL.
- Validate sorting and filtering parameters against allowlists.

### 5.5 Rate limiting

Implement rate limiting for:

- Login.
- OTP generation and verification.
- Password reset.
- API requests.
- SOS abuse prevention.
- File uploads.
- Payment requests.

Ensure emergency SOS functionality is not accidentally blocked by ordinary rate limits.

### 5.6 Secure cookies

Configure:

- HttpOnly.
- Secure.
- Appropriate SameSite policy.
- Session expiration.
- CSRF protection.
- Secure logout and session invalidation.

Also implement secure mobile token storage and session revocation.

### Additional mandatory protections

- Encrypt sensitive personal and health information.
- Mask Aadhaar and bank numbers.
- Apply consent and purpose tracking.
- Protect uploaded documents and service photographs.
- Prevent unauthorised access to medical records.
- Maintain immutable or tamper-evident audit records.
- Secure file downloads with authorised access.
- Implement account lockout and suspicious-login detection.

# 6. 📈 SCALABLE — SCALABILITY AND SYSTEM ARCHITECTURE

### 6.1 Horizontal scaling

Design backend services so additional application instances can be added without changing application functionality.

### 6.2 Job queues

Move heavy background operations to queues, including:

- WhatsApp notifications.
- SMS notifications.
- Email notifications.
- Report generation.
- Bulk volunteer verification processing.
- Bulk payment processing.
- Image conversion.
- Certificate generation.
- Data exports.
- Scheduled reminders.

Implement retry policies and failed-job monitoring.

### 6.3 Stateless servers

- Keep application servers stateless.
- Store shared sessions in an appropriate centralised store.
- Store files in shared object storage.
- Keep temporary processing state outside individual application instances.
- Support multiple application servers.

### 6.4 Load balancing

- Configure a load balancer.
- Implement health checks.
- Support automatic traffic distribution.
- Support graceful removal of unhealthy instances.

### 6.5 Circuit breakers

Implement circuit breakers for external services:

- Payment gateways.
- SMS providers.
- WhatsApp APIs.
- Aadhaar/DigiLocker integrations.
- Bank verification services.
- Maps and GPS services.
- Cloud storage.

Ensure that an external service failure does not bring down the entire platform.

### 6.6 Idempotency keys

Implement idempotency protection for:

- Payment initiation.
- Bulk payout.
- Incentive approval.
- Volunteer duty assignment.
- Visit report submission.
- Attendance submission.
- SOS event processing where applicable.

Prevent duplicate transactions and duplicate service records caused by retries or offline synchronisation.

# 7. 🛟 RELIABLE — RELIABILITY AND MONITORING

### 7.1 Automated backups

Implement:

- Automated database backups.
- Scheduled file backups.
- Encrypted backup storage.
- Backup retention policies.
- Point-in-time recovery where supported.
- Automated backup verification.
- Periodic restoration testing.

### 7.2 Structured logging

Use structured logs with:

- Timestamp.
- User ID.
- Role.
- Request ID.
- API endpoint.
- Action.
- Response status.
- Error details.
- Execution duration.

Never log passwords, OTPs, access tokens, full Aadhaar numbers or bank credentials.

### 7.3 OpenTelemetry tracing

Implement distributed tracing across:

- Frontend requests.
- Backend APIs.
- Database queries.
- Background jobs.
- External integrations.
- Notification services.

Use trace IDs to investigate failures across services.

### 7.4 API timeouts

- Configure connection timeouts.
- Configure request timeouts.
- Configure external API timeouts.
- Configure queue job timeouts.
- Implement retries with exponential backoff and jitter where appropriate.
- Avoid indefinite waiting.

### 7.5 Integration tests

Develop automated integration tests for:

- Authentication.
- RBAC.
- Volunteer verification.
- College verification.
- Elder registration.
- Care-plan subscription.
- Visit scheduling.
- GPS attendance.
- Photo/OTP verification.
- Incentive approval.
- Payment processing.
- SOS and notifications.
- Offline synchronisation.
- Complaint escalation.

### 7.6 Automated rollbacks

Implement:

- Version-controlled releases.
- Deployment health checks.
- Failed deployment detection.
- Automated application rollback.
- Database migration rollback strategy.
- Backup-based recovery procedures.

Never automatically reverse a financial transaction or irreversible database operation without a controlled recovery procedure.

### 7.7 Monitor p95 API latency

Monitor:

- Average API response time.
- p50 latency.
- p95 latency.
- p99 latency.
- Error rate.
- Database query duration.
- Queue processing time.
- Cache hit ratio.
- CPU and memory usage.
- Disk utilisation.
- API throughput.

Create alerts when service performance crosses approved thresholds.

# 8. PROJECT-SPECIFIC PERFORMANCE AND SECURITY RULES

The following rules must remain intact throughout implementation.

### Elderly application

- Maximum three primary options per screen.
- Large buttons.
- Hindi and local-language support.
- Voice guidance.
- SOS alert delivery target of 5 seconds to the operations desk.
- Emergency response KPI of 60 seconds.

### Supervisor application

- GPS attendance.
- 200-metre check-in exception handling.
- Photo and OTP evidence.
- Offline data retention up to 7 days.
- Automatic synchronisation after connectivity returns.

### Family application

- Visit report availability target of 15 minutes.
- Emergency notifications.
- Secure access to linked elderly profiles.

### Volunteer application

- Minimum age of 18 years.
- College verification.
- Police verification tracking.
- Training before sensitive duties.
- One account per volunteer profile.
- Bank account in the volunteer's own name.
- No incentive without verified service proof.

### Manager application

- Late visit escalation after 2 hours.
- Complaint first-response target of 48 hours.
- Payment recommendation before finance processing.

### Admin application

- State and district dashboards.
- Verification oversight.
- Payment batches.
- Audit logs.
- Organisation-level reporting.

### College Nodal application

- Own-college student access only.
- No full medical or bank details.
- Access to verification, service hours and certificates.

# 9. DEVELOPMENT EXECUTION PLAN

Do not attempt to generate the entire platform in one uncontrolled coding operation.

Follow these phases.

## Phase 1 — Documentation and architecture

1. Extract all 20 documents.
2. Review the complete PRD.
3. Identify missing requirements and contradictions.
4. Map all 32 improvements to relevant modules.
5. Prepare system architecture.
6. Prepare database architecture.
7. Prepare API architecture.
8. Prepare security architecture.
9. Prepare deployment architecture.
10. Prepare an implementation roadmap.

Deliverable: Approved Technical Architecture and Development Plan.

## Phase 2 — Core backend

Develop:

- Authentication.
- User management.
- RBAC.
- Organisation and district management.
- College management.
- Verification engine.
- Audit logging.
- Notification infrastructure.
- Redis caching.
- Queue infrastructure.

## Phase 3 — Volunteer and Nodal applications

Develop:

- Volunteer registration.
- KYC and college verification.
- Police verification tracking.
- Training and tests.
- Shift marketplace.
- Attendance.
- Service proof.
- Digital ID.
- Certificates.
- Nodal dashboard.

## Phase 4 — Admin and Manager applications

Develop:

- Executive dashboard.
- District management.
- Team management.
- Customer onboarding.
- Verification oversight.
- Visit scheduling.
- Incentive recommendation.
- Payment management.
- Reports and audit.

## Phase 5 — Supervisor application

Develop:

- Assignment dashboard.
- GPS attendance.
- Check-in/check-out.
- Visit checklist.
- Photo/OTP verification.
- Incident reporting.
- Offline storage and synchronisation.
- Report approval.

## Phase 6 — Family and Elderly applications

Develop:

- Elderly profile and consent.
- Care plans.
- Subscription.
- Family dashboard.
- Visit timeline.
- Reports and photographs.
- Medicine reminders.
- Calling functionality.
- SOS and emergency alerts.
- Voice and Hindi support.

## Phase 7 — Payment and integrations

Implement:

- Payment gateway.
- Bulk payouts.
- WhatsApp.
- SMS.
- Maps/GPS.
- Aadhaar/DigiLocker where authorised.
- PAN/bank verification.
- Cloud storage.
- Accounting integration.

## Phase 8 — Performance and security

Implement and validate all 32 improvements listed in this prompt.

## Phase 9 — Testing and pilot

- Unit testing.
- Integration testing.
- System testing.
- Security testing.
- Performance testing.
- Offline testing.
- User acceptance testing.
- One-district pilot.

## Phase 10 — Production deployment

- Production infrastructure.
- Load balancing.
- Monitoring.
- Backup and recovery.
- CI/CD.
- Automated rollback.
- Production security audit.
- State-level rollout readiness.

# 10. REQUIRED DELIVERABLES

Maintain the following project artefacts:

1. Updated PRD.
2. Updated SRS.
3. Updated HLD.
4. Updated LLD.
5. Updated architecture diagrams.
6. Updated ERD and database schema.
7. Updated API documentation.
8. Updated RBAC matrix.
9. Updated security checklist.
10. Performance optimisation report.
11. Scalability architecture.
12. Integration test suite.
13. Automated deployment pipeline.
14. Monitoring dashboard.
15. Backup and disaster recovery guide.
16. Deployment and rollback guide.
17. Updated user manuals.
18. Developer documentation.
19. Release notes.
20. Final UAT and production-readiness report.

Also create:

- `IMPLEMENTATION_PLAN.md`
- `TASK_TRACKER.md`
- `ARCHITECTURE_DECISIONS.md`
- `SECURITY_CHECKLIST.md`
- `PERFORMANCE_CHECKLIST.md`
- `DEPLOYMENT_CHECKLIST.md`
- `TEST_RESULTS.md`
- `CHANGELOG.md`
- `AGENTS.md` or `CLAUDE.md` for AI coding-agent instructions.

# 11. QUALITY CONTROL AND ACCEPTANCE CRITERIA

Before marking any module complete, verify:

- [ ] All original PRD features are implemented.
- [ ] RBAC is enforced on the backend.
- [ ] No sensitive information is exposed to unauthorised users.
- [ ] Database queries are optimised.
- [ ] API pagination is functional.
- [ ] Search debouncing is implemented.
- [ ] Redis caching is working with correct invalidation.
- [ ] Images are optimised.
- [ ] UI is responsive.
- [ ] Skeleton loaders and empty states are available.
- [ ] Secure password hashing is implemented.
- [ ] API rate limiting is functional.
- [ ] Background jobs are processed reliably.
- [ ] Idempotency is implemented for critical operations.
- [ ] Offline synchronisation is tested.
- [ ] Structured logging is operational.
- [ ] OpenTelemetry tracing is operational.
- [ ] Automated backups are verified.
- [ ] Integration tests pass.
- [ ] Rollback procedures are tested.
- [ ] p95 API latency is monitored.

Do not mark an item complete merely because code has been generated. Require successful tests or documented verification evidence.

# 12. FINAL INSTRUCTIONS TO AI CODING AGENT

1. Read the entire documentation package before writing code.
2. Preserve all requirements in the original Master PRD.
3. Do not invent missing business rules or silently resolve open decisions.
4. Identify dependencies between modules.
5. Implement reusable components and services.
6. Follow secure coding standards.
7. Write automated tests alongside implementation.
8. Maintain documentation whenever code or architecture changes.
9. Do not leave dummy buttons, placeholder APIs or non-functional navigation.
10. Do not claim an integration is operational until it has been tested against the actual provider or a clearly identified test environment.
11. Maintain a task tracker and record completed work.
12. Stop and report blockers requiring business-owner approval.

**FINAL OBJECTIVE:**

Deliver a complete, production-ready Red Cross Care & Volunteer Platform that provides reliable elder-care services, verified college-volunteer management, transparent incentives, emergency response, district/state administration and secure family access.

The system must be fast, visually polished, secure, scalable and reliable.

**Core operating principle:**

NO VERIFIED IDENTITY, NO SERVICE.

NO VERIFIED SERVICE, NO INCENTIVE.

NO UNAUTHORISED ACCESS, NO DATA EXPOSURE.

NO UNTESTED RELEASE, NO PRODUCTION DEPLOYMENT.