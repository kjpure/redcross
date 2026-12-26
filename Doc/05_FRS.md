# Functional Requirement Specification — Module Catalogue

| Module | Required functions | Primary roles |
|---|---|---|
| Organisation & District | Create/manage organisation and district hierarchy | Admin |
| User & Role | Accounts, roles, permissions, status | Admin |
| Elder Customer | Onboarding, profile, consent, health profile | Admin, Manager, Family, Elderly |
| Care Plan & Subscription | Plans, payment, renewal | Admin, Family |
| Visit Management | Calendar, assignment, status, exceptions | Manager, Supervisor, Family |
| Visit Report | Checklist, notes, photos, OTP, review | Volunteer/staff, Supervisor, Family |
| SOS & Emergency | SOS trigger, operations alert, family alert | Elderly, Family, Operations |
| Volunteer | Registration, KYC, digital ID, profile | Volunteer, Manager, Admin |
| Verification | College, identity/KYC, police status | Nodal, Manager, Admin |
| Training | Modules, test, completion, certificate | Volunteer, Nodal, Admin |
| Shift & Assignment | Marketplace, acceptance, duty allocation | Volunteer, Manager, Supervisor |
| Attendance | GPS/time check-in/out | Volunteer, Supervisor |
| Service Proof | Evidence capture and approval | Volunteer, Supervisor |
| Incentive & Payment | Rate/amount, recommendation, approval, transaction | Manager, Admin, Volunteer |
| College Nodal | Own-college roster, confirmation, hours, certificates | Nodal |
| Complaint & Incident | Intake, confidentiality, triage, escalation | All roles, Manager, Admin |
| Notification | In-app, SMS, WhatsApp alerts | All roles |
| Reporting & Audit | Dashboards, exports, immutable activity history | Admin, Manager |

## Validation rules
- Volunteer age must be 18+.
- Volunteer bank account must be in the volunteer's own name; one account per profile.
- Sensitive duty requires training completion.
- Check-in outside 200 m requires a reason.
- Approval requires photo and OTP evidence.
- No incentive without approved service proof.
- Nodal access is limited to own-college students and excludes full medical/bank data.
- Every approval, payment and data change is audit logged.

## Workflow statuses
Use configurable status dictionaries for verification, visit, shift, complaint, training and payment. Exact status names and transition permissions require design approval.
