# High-Level Design

## System overview
Seven role applications connect to a common backend and shared services. Role-based APIs expose only the data and actions authorised for each user.

## Major subsystems
- Access: account, login, role, scope and session.
- Verification: identity/KYC, college and police verification tracking.
- Elder-care: elderly profile, consent, care plan, subscription, visit and report.
- Volunteer operations: volunteer profile, training, shift, assignment, attendance and service proof.
- Finance: incentive calculation/record, recommendation, approval and payment transaction.
- Safety: SOS, incident, complaint and escalation.
- Communication: in-app, SMS and WhatsApp notifications.
- Governance: dashboards, exports and audit logs.

## Main interfaces
Role applications ↔ authenticated API ↔ domain services ↔ relational data store and evidence storage ↔ external providers.

## Cross-application flow: elder care
Family registration → elderly profile/consent → plan payment → Manager assigns care manager → visit → Supervisor quality check → report/photo to Family → SOS triggers operations alert and family notification.

## Cross-application flow: volunteer
Volunteer registration → Nodal college confirmation → Manager/system tracks police verification → training/test → shift acceptance → attendance and service proof → Supervisor approval → Manager payment recommendation → Admin payment/audit oversight.

## Design constraints
- Common backend; separate app experiences.
- Payment and verification segregation.
- Audit every change.
- Nodal sees own-college students only and no full medical/bank data.
- Supervisor offline data retained up to 7 days.
