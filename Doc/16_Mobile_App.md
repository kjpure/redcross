# Mobile Application Specification

## Mobile clients
The PRD identifies role applications for Elderly, Family, Volunteer and Supervisor, and also lists separate role-based applications for Admin, Manager and Nodal. Whether every role requires a native mobile app or some roles use responsive web is not specified.

## Mobile-specific requirements
- Supervisor: GPS attendance, checklist, photo/OTP proof, incident reporting, offline mode with data retained up to 7 days.
- Elderly: three-or-fewer options per screen, large buttons, voice guidance, Hindi/local language, accidental-action confirmation, SOS.
- Family: care timeline, reports/photos, health profile, plans/payments and emergency alerts.
- Volunteer: KYC/document capture, training, shifts, GPS attendance, proof, earnings, digital ID, SOS and complaints.
- Nodal: college-scoped student verification, training, service hours and certificates.

## Device capabilities
GPS/location; camera/photo capture; notifications; phone/call integration; local storage for offline operation. Exact permissions, minimum OS versions and device support matrix remain TBD.

## Offline and sync
Supervisor offline records may be stored for up to 7 days. Define encryption at rest, retry policy, duplicate prevention, conflict handling, expiry and remote logout before release.

## Accessibility
Large touch targets, simple Hindi/local language, voice guidance for Elderly app and clear confirmation for critical actions.
