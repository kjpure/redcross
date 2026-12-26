# Software Requirements Specification — Red Cross Care & Volunteer Platform

## 1. Purpose
Specify the software behaviour for the seven role applications and shared backend described in Master PRD v1.0.

## 2. System context
Separate role-based applications communicate with a common backend providing identity, verification, scheduling, notification, payment and audit services.

## 3. Functional requirements
- **FR-001 Identity:** register/login users and associate role, organisation/district/college scope and status.
- **FR-002 Verification:** track identity/KYC, college and police verification states; restrict service until required verification is complete.
- **FR-003 Elder onboarding:** family registers an elderly person, records profile and consent, and selects/pays for a plan.
- **FR-004 Care assignment:** Manager assigns a care manager; no customer may remain unassigned.
- **FR-005 Visits:** schedule visits and shifts; expose assigned work to relevant staff.
- **FR-006 Attendance:** capture GPS and time; require reason when check-in is more than 200 metres away.
- **FR-007 Service evidence:** capture checklist, photo and OTP; do not approve a visit without photo and OTP.
- **FR-008 Review:** Supervisor approves or returns reports; red flags alert Manager.
- **FR-009 Family reporting:** make visit report available to family within 15 minutes target.
- **FR-010 Elderly assistance:** SOS, medicine reminder, family call, care-manager call, today's visit and voice/language support.
- **FR-011 Volunteer lifecycle:** registration, KYC, college confirmation, police-verification tracking, training/test, shifts, attendance, service proof, earnings and digital ID.
- **FR-012 Incentive:** calculate/record incentive and route for Manager recommendation and Admin oversight; release only after verified service proof.
- **FR-013 Nodal:** restrict student access to own college; expose confirmation, hours and certificates only; no full medical/bank information.
- **FR-014 Complaints/incidents:** accept complaints from all roles, route and escalate; first response target 48 hours.
- **FR-015 Notifications:** WhatsApp/SMS and in-app alerts; late-visit escalation after 2 hours; renewal reminder 7 days before due.
- **FR-016 Audit:** log every change, approval and payment.
- **FR-017 Reporting:** district/state performance and export capability.
- **FR-018 Offline:** Supervisor app retains offline data for up to 7 days and syncs when connectivity returns.

## 4. Access and security
Enforce role-based and organisational scope at the backend, not only in the UI. Separate verification and payment duties. Encrypt sensitive data; mask Aadhaar and bank numbers; record consent and purpose; keep complainant identity confidential.

## 5. External interfaces
Aadhaar/DigiLocker; PAN and bank verification; payment gateway/bulk payout; WhatsApp/SMS; maps/GPS; cloud storage; accounting system. Availability, provider, API contracts and approval basis remain to be selected.

## 6. Acceptance
Requirements are accepted only when corresponding test cases pass and the product owner approves UAT. Numeric targets in the PRD are target KPIs, not independently validated service guarantees.
