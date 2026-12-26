# Data Dictionary — Initial Inventory

This is an entity-level dictionary from the supplied PRD. Field-level definitions, data types, allowed values and mandatory status are not specified and must be designed before implementation.

| Entity | Meaning / contents stated in PRD |
|---|---|
| User | Login, role and status |
| Elder | Elderly profile and health information |
| FamilyMember | Family member and payer |
| CarePlan | Plan and services |
| Subscription | Payment and renewal |
| Visit | Visit, time and staff |
| VisitReport | Checklist, photos and notes |
| Volunteer | Student profile |
| College | College and Nodal Officer |
| Verification | KYC, police and college verification |
| Training | Modules and certificates |
| Shift | Event/duty and capacity |
| Assignment | Volunteer and duty linkage |
| Attendance | GPS and time |
| ServiceProof | Photo, OTP and approval |
| Incentive | Rate and amount |
| Payment | Transaction |
| Incident | Complaint and safety incident |
| AuditLog | Every change |

## Data classification
Sensitive: health profile, identity/KYC, Aadhaar, PAN, bank details, emergency contacts, complaint identity and evidence photos. Apply encryption, masking, least privilege and purpose/consent records as specified by the PRD.
