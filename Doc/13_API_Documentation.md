# API Documentation — Contract Planning

## API domains
1. Authentication and user profile
2. Organisation/district/college
3. Verification and KYC status
4. Elder and family profile/consent
5. Care plans and subscriptions
6. Visits and visit reports
7. SOS and emergency alerts
8. Volunteer profile and documents
9. Training and certificates
10. Shifts, assignments and attendance
11. Service proof and review
12. Incentives and payments
13. Complaints/incidents
14. Notifications
15. Dashboards, exports and audit

## Contract requirements
For each endpoint define method, path, purpose, authentication, role/scope permission, request schema, response schema, validation, error codes, pagination, idempotency and audit behaviour.

## Integration interfaces
Aadhaar/DigiLocker; PAN/bank verification; payment gateway/bulk payout; WhatsApp/SMS; Maps/GPS; cloud storage; accounting system.

## Security
Use authenticated APIs; enforce role and data scope server-side; mask sensitive identifiers; log approvals/payments; do not expose full medical/bank details to Nodal users.

## Not yet defined
No endpoint paths, payloads, API version, auth protocol, provider credentials or rate limits are supplied in the PRD. These must not be assumed.
