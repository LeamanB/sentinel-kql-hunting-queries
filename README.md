# KQL Hunting Queries for Microsoft Sentinel

This repository contains KQL hunting queries built and validated in Microsoft Sentinel. This was made in direct response to completing the **Construct KQL Statements for Microsoft Sentinel** Microsoft Learn course.  

---

## Queries

### 1. Anomalous Sign-In Activity
Aggregates authentication attempts and failures by user and IP address to highlight abnormal login behavior and prioritize investigation targets.

![Anomalous Sign-In Activity](screenshots/anomalous-signins.png)


### 2. Suspicious Authentication Patterns
This query focuses on repeated failed sign-ins across applications and IP addresses, supporting investigations into credential abuse, misconfiguration, or brute-force activity.

![Suspicious Authentication Patterns](screenshots/suspicious-authentication-patterns.png)


### 3. Audit Activity Summary
Summarizes Azure AD audit events by operation type to provide visibility into recent identity and administrative changes within the tenant.

![Audit Activity Summary](screenshots/audit-activity-summary.png)

---


## Author
Leaman Brown