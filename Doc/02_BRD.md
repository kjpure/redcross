# Business Requirement Document — Red Cross Care & Volunteer Platform

## Business context
The organisation needs a unified operational system instead of disconnected registers, WhatsApp groups and spreadsheets.

## Business objectives
1. Verify every platform user.
2. Provide elder-care services and family visibility.
3. Recruit, verify, train, schedule and recognise college volunteers.
4. Monitor operations, service quality, incidents, complaints and payments.
5. Maintain auditable evidence of service and payment decisions.

## Stakeholder groups
HQ/State Admin; District/City Manager; Field Supervisor; Elderly person; Family member/payer; College Volunteer; College Nodal Officer.

## Business capabilities required
- Shared identity, login, verification, scheduling, notification, payment and audit services.
- Elder profile, care plan, subscription, visit scheduling, visit reports and SOS.
- Volunteer profile, college/KYC/police verification tracking, training, shifts, attendance, service proof, incentives and certificates.
- District/state dashboards, complaint escalation, reporting and exports.

## Business rules from source
- No service before identity verification.
- No incentive before verified service proof.
- Payment and verification must be performed by separate people.
- Every change must be audit logged.
- Nodal officers see only students of their own college and must not see full medical or bank information.
- Customer must not remain without an assigned care manager.
- Late visits escalate after 2 hours; complaint first response within 48 hours.
- Visit report target: within 15 minutes; payment reminder: 7 days before renewal.
- Supervisor check-in more than 200 metres away requires a reason; photo and OTP are required for approval.
- Volunteer must be 18+, bank account must be in volunteer's name, one account per profile, and sensitive duty requires training.

## Success measures
80% volunteers verified within 7 days; 95% visits with GPS and proof; 95% payments accurate and on time; 90% reports delivered within 15 minutes; emergency response within 60 seconds; family satisfaction above 4/5; fraudulent claims below 2%.

## Decisions pending
Separate Elderly app or Family app feature; Nodal authority to approve service hours; Manager approval vs recommendation for payments; universal police verification requirement; simultaneous or phased launch of elder-care and volunteer services.
