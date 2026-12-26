# Database Design & ERD Specification

## Source-defined entities
User, Elder, FamilyMember, CarePlan, Subscription, Visit, VisitReport, Volunteer, College, Verification, Training, Shift, Assignment, Attendance, ServiceProof, Incentive, Payment, Incident, AuditLog.

## Recommended supporting entities
Role, Permission, UserRole, Organisation, District, Consent, Notification, Complaint, Document, Certificate, PaymentBatch, IntegrationLog. These are design recommendations derived from the source workflows, not entities explicitly enumerated in the source PRD.

## Key data domains
- Identity and role scope
- Elder profile and health information
- Family relationships and consent
- Care plan and subscription
- Visit scheduling and report evidence
- Volunteer and college affiliation
- KYC/college/police verification
- Training and certificate
- Shift and assignment
- GPS attendance and service proof
- Incentive and payment
- Incident, complaint and audit

## Security constraints
Encrypt sensitive data; mask Aadhaar and bank numbers; restrict Nodal access; record consent and purpose; maintain audit records; host data in India.

## ERD and schema items to finalise
Primary/foreign keys, field types, indexes, retention periods, soft-delete policy, evidence metadata, consent versioning, payment reconciliation fields and offline sync identifiers.
