# Low-Level Design — Implementation Blueprint

This document translates the PRD into implementable domain behaviour. Exact framework, table naming conventions and API contracts remain subject to technical approval.

## Suggested domain entities
User, Role, Permission, Organisation, District, College, Elder, FamilyMember, CarePlan, Subscription, Visit, VisitReport, Volunteer, Verification, Training, Shift, Assignment, Attendance, ServiceProof, Incentive, Payment, Incident, AuditLog.

## Core relationships
- User has one or more role assignments and an organisational scope.
- Elder has family relationships, consent records, care plans, subscriptions and visits.
- Visit has assigned staff/volunteer, attendance and visit report.
- Volunteer belongs to a College and has verification, training, shift assignments, attendance, service proofs and incentives.
- Shift has assignments; assignment links Volunteer and Shift.
- ServiceProof is reviewed by Supervisor before incentive eligibility.
- Payment references approved payable items and is audited.

## Transaction rules
1. Do not mark service eligible for incentive until required proof is submitted and approved.
2. Keep verification and payment approval responsibilities separate.
3. Record before/after values or equivalent audit metadata for sensitive changes.
4. Enforce duplicate bank-account restriction per volunteer profile.
5. Prevent Nodal queries from crossing college scope.
6. Prevent supervisor approval when photo or OTP is absent.

## Offline behaviour
Supervisor app stores work data for up to 7 days. Queue uploads and reconcile server responses on reconnect. Conflict resolution, encryption at rest and device logout behaviour require technical decisions.

## Error handling
Use stable error codes for permission denial, incomplete verification, missing evidence, invalid geofence reason, duplicate bank account, stale offline update and payment state conflict. Exact codes to be defined in API contract.
