# Software Architecture Document

## Architectural style
A shared backend with multiple role-specific applications. The PRD explicitly requires common identity/login, verification, scheduling, notification, payment and audit services, while maintaining separate user experiences.

## Logical components
1. Identity and access service
2. Organisation/district/college directory
3. Verification service
4. Elder-care and care-plan service
5. Visit and scheduling service
6. Volunteer, training and shift service
7. Attendance and service-proof service
8. Incentive and payment service
9. Incident/complaint service
10. Notification service
11. Reporting and audit service
12. File/photo evidence storage

## Application clients
Admin, Manager, Supervisor, Elderly, Family, Volunteer and College Nodal applications.

## Data boundaries
Enforce least privilege and scope: district-level access for Manager; assigned work for Supervisor; own elderly/family records for Family/Elderly; own profile and shifts for Volunteer; own college students for Nodal; organisation/state oversight for Admin. Exact hierarchy configuration needs confirmation.

## Integration boundaries
Aadhaar/DigiLocker, PAN/bank verification, payment and bulk payout, WhatsApp/SMS, Maps/GPS, cloud storage and accounting system.

## Deployment principles
Pilot one district before state rollout. PRD requires India-hosted data. Hosting topology, cloud vendor, availability objectives, disaster recovery targets and environments are TBD.

## Architecture decisions required
Choose framework/runtime, database, queue/cache, object storage, identity provider, API style, observability stack, offline sync conflict strategy and integration vendors. These are not fixed in the supplied PRD.
