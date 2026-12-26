# Product Requirement Document — Red Cross Care & Volunteer Platform
**Version 1.0**

## Product vision
A unified platform with separate role-oriented applications and one shared backend for elder-care delivery and verified volunteer operations.

## Applications
1. Admin
2. Manager
3. Supervisor
4. Elderly
5. Family
6. Volunteer
7. College Nodal Officer

## Shared platform capabilities
Single identity/login; verification engine; scheduling engine; notifications; payments; audit logs; separate apps on a common backend.

## Functional product areas
### Elder-care
Family registration; elderly profile and consent; care-plan payment; care-manager assignment; supervisor quality review; visit report with photo; SOS and operations alert; medicine reminders; family/care-manager calling; teleconsultation and emergency support.

### Volunteer
Volunteer registration/KYC; college confirmation by Nodal; police-verification tracking; training and test; shift acceptance; GPS attendance; checklist and service proof; supervisor approval; Manager payment recommendation; Admin payment oversight; digital ID, certificates, earnings, SOS and complaints.

## Role-specific products
- **Admin:** organisation/districts, users/roles, verification oversight, elderly customers/plans, finance/payments, safety/complaints, training/certificates, reports/audit, settings.
- **Manager:** daily dashboard, care-manager/supervisor assignments, visit/shift calendar, onboarding, volunteer verification, payment recommendation, complaints/escalation, district reports.
- **Supervisor:** assignments, GPS attendance, checklist, photo/OTP, report approval/return, incident reporting, feedback, offline mode.
- **Elderly:** SOS, medicine reminder, family call, care-manager call, today's visit, language/voice assistance; simple interface with no more than three options per screen.
- **Family:** elderly status, next visit, reports/photos, health profile, plans/payments, emergency alerts, contact, feedback/complaint.
- **Volunteer:** registration/KYC, college/police verification status, training/certificate, shift marketplace, GPS attendance, proof, earnings/payment, digital ID, SOS/complaint.
- **Nodal:** own-college student roster, identity/college confirmation, training status, service hours, shifts, certificates, complaints/warnings.

## Non-functional product expectations
Role-based data isolation; encrypted sensitive data; masked Aadhaar/bank details; consent and purpose records; India hosting; auditability; offline supervisor data retention up to 7 days; SOS operations alert target 5 seconds from Elderly app; emergency response KPI 60 seconds.

## MVP
Weeks 1–4: Volunteer, Nodal, Admin. Weeks 5–7: Supervisor, Manager. Weeks 8–10: Family, Elderly. Weeks 11–12: payments, reports and pilot.

## Open product decisions
Carry forward all five decisions listed in the source PRD; do not treat them as approved requirements until the product owner resolves them.
