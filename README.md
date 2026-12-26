# ssh-log-analysis
SOC Tier 1 investigation of suspicious SSH authentication activity using Linux commands, log filtering, log correlation, context analysis, and incident escalation.

SOC ANALYST – SSH LOG INVESTIGATION

DESCRIPTION

This investigation focuses on analyzing authentication logs to identify suspicious login activities, correlate information from multiple log sources, verify authorized access, and determine whether escalation is required.


1. LOG ANALYSIS

Command:
less auth.log

Suspicious authentication activity detected.
Possible brute-force attack.

| Field                 | Finding        |
|-----------------------|----------------|
| Source IP             | 198.51.100.17  |
| Username              | eva            |
| Failed login attempts | 5              |
| Successful login      | 1              |
| Login time            | 09:03:10 UTC   |
| Disconnection time    | 09:05:00 UTC   |
| Session duration      | 1 min 50 sec   |


2. LOG FILTERING

Command:
grep -F "198.51.100.17" auth.log

Verify whether the IP address accessed or attempted to access other accounts.

Command:
grep -w "eva" auth.log

Verify whether other IP addresses accessed or attempted to access Eva’s account.


3. LOG CORRELATION

Command:
grep -nF "198.51.100.17" events.csv

Compare information from other logs to find supporting evidence of the same activities.

| Information        | auth.log      | events.csv    |
|--------------------|---------------|---------------|
| Source IP          | 198.51.100.17 | 198.51.100.17 |
| Username           | eva           | eva           |
| Hostname           | lab01         | lab01         |
| Failed logins      | 5             | 5             |
| Successful login   | 1             | 1             |
| Login time         | 09:03:10      | 09:03:10      |
| Disconnection time | 09:05:00      | Not recorded  |

Both log sources confirm the same authentication activities. The disconnection event appears only in auth.log.


4. CONTEXT ANALYSIS

Compare the collected information with the organization's network environment to determine whether the source IP is authorized to access the SSH server.

| Element                 | Information   |
|-------------------------|---------------|
| SSH Server              | lab01         |
| Approved SSH Gateway    | 192.0.2.8     |
| Approved Backup Service | 192.0.2.5     |
| Eva's Workstation       | WS-07         |
| Eva's Workstation IP    | 192.0.2.27    |
| Sam's Workstation       | WS-08         |
| Sam's Workstation IP    | 192.0.2.28    |
| Suspicious IP           | 198.51.100.17 |

The suspicious IP address does not match Eva’s workstation IP, the approved SSH gateway, or the approved backup service.

The source IP is not approved for SSH access according to the provided information.


5. FINAL CONCLUSION & ESCALATION DECISION

| Element               | Conclusion                    |
|-----------------------|-------------------------------|
| Incident type         | Suspicious SSH Authentication |
| Suspected attack      | Brute-Force Attack            |
| Target account        | eva                           |
| Target server         | lab01                         |
| Source IP             | 198.51.100.17                 |
| Failed attempts       | 5                             |
| Successful logins     | 1                             |
| First failed attempt  | 09:02:01 UTC                  |
| Successful login time | 09:03:10 UTC                  |
| Time before success   | 1 min 09 sec                  |
| Source authorization  | Not approved                  |
| Severity              | HIGH                          |
| Decision              | Escalate to Tier 2            |


ESCALATION JUSTIFICATION

Five failed SSH authentication attempts followed by a successful login within 1 minute and 9 seconds from an unapproved IP address indicate a possible brute-force attack and potential account compromise.

Escalate the incident to SOC Tier 2 for further investigation.


6. INCIDENT DOCUMENTATION

Document all investigation steps, commands used, collected evidence, findings, timestamps, severity assessment, and escalation decisions in the incident ticket.
