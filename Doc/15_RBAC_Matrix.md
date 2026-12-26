# RBAC Permission Matrix

| Function | Admin | Manager | Supervisor | Family | Elderly | Volunteer | Nodal |
|---|---|---|---|---|---|---|---|
| Add new customer | Yes | Yes | No | Self | No | No | No |
| View health profile | Yes | District | Assigned | Own | Own | Limited | No |
| Schedule visit | Yes | Yes | Yes | No | No | Own | No |
| Visit report | Yes | Yes | Yes | View | View | Write | No |
| Volunteer verification | Yes | Yes | No | No | No | Own | College |
| Incentive approval | Yes | Yes | Recommend | No | No | View own | No |
| Payment | Yes | No | No | Own | No | Own | No |
| Complaint | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Audit log | Yes | District | No | No | No | No | No |

## Enforcement notes
- Apply permissions at API and data-query level.
- Manager access is district-scoped.
- Supervisor access should be assignment-scoped where applicable.
- Family/Elderly access is limited to their own linked records.
- Volunteer access is limited to own profile, shifts, proof and payment information.
- Nodal access is restricted to own college; show confirmation, hours and certificates only; exclude full medical and bank information.
- Admin has organisation/state oversight as described in PRD.
- Payment and verification duties must be separated.

## Items to approve
Exact meaning of “limited”, “own”, “assigned”, district hierarchy, delegation, temporary access and Nodal service-hour approval must be specified by product owner.
