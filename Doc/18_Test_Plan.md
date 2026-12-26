# Software Test Plan

## Test scope
Seven role applications; shared identity/verification/scheduling/notification/payment/audit services; elder-care and volunteer workflows; integrations; offline behaviour; security and reporting.

## Critical acceptance scenarios
1. Unverified volunteer cannot accept/perform restricted service.
2. Volunteer must be 18+.
3. Duplicate bank account across volunteer profiles is blocked.
4. Sensitive duty is unavailable until training/test is complete.
5. Nodal cannot view students outside own college.
6. Nodal cannot view full medical or bank details.
7. Check-in beyond 200 m requires a reason.
8. Supervisor cannot approve service without photo and OTP.
9. No incentive is payable before approved service proof.
10. Payment and verification duties are segregated.
11. Every change, approval and payment is audited.
12. Elderly SOS reaches operations alert target within 5 seconds.
13. Supervisor offline data remains available up to 7 days and syncs correctly.
14. Late visit escalation occurs after 2 hours.
15. Complaint first response is tracked against 48-hour target.
16. Family report delivery is measured against 15-minute target.
17. Renewal reminder is issued 7 days before due.

## Test types
Unit, integration, system, end-to-end, role/permission, offline/sync, device/browser compatibility, performance, security/VAPT, regression and UAT.

## KPI validation
Measure the PRD targets: 80% verification within 7 days; 95% visits with GPS/proof; 95% accurate/on-time payments; 90% reports within 15 minutes; 60-second emergency response; satisfaction above 4/5; fraudulent claims below 2%.

## Test artefacts
Detailed test cases, test data, traceability matrix, defect register, test execution evidence, UAT sign-off and closure report are still to be created.
