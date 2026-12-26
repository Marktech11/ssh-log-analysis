# ssh-log-analysis
SOC Tier 1 investigation of suspicious SSH authentication activity using Linux commands, log filtering, log correlation, context analysis, and incident escalation.
SSH Log Investigation
Description
The purpose of this investigation is to identify suspicious authentication activity by reviewing SSH logs, filtering relevant events, comparing log sources, and verifying whether the source IP is authorized.
1. Log Analysis
less auth.log
Suspicious authentication activity detected. Possible brute-force attack.
Field	Finding
Source IP	198.51.100.17
Username	eva
Failed login attempts	5
Successful login	1
Login time	09:03:10 UTC
Disconnection time	09:05:00 UTC
Session duration	1 min 50 sec
2. Log Filtering
grep -F "198.51.100.17" auth.log
Verify whether the IP address accessed or attempted to access other accounts.
grep -w "eva" auth.log
Verify whether other IP addresses accessed or attempted to access Eva’s account.
3. Log Correlation
grep -nF "198.51.100.17" events.csv
Compare information from other logs to find supporting evidence of the same activities.
Information	auth.log	events.csv
Source IP	198.51.100.17	198.51.100.17
Username	eva	eva
Hostname	lab01	lab01
Failed logins	5	5
Successful login	1	1
Login time	09:03:10	09:03:10
Disconnection time	09:05:00	Not recorded
Both logs show the same authentication activity. The disconnection event appears only in auth.log.
4. Context Analysis
Compare the collected information with the organization's network environment to verify whether the source IP is authorized to access the SSH server.
Element	Information
SSH Server	lab01
Approved SSH Gateway	192.0.2.8
Approved Backup Service	192.0.2.5
Eva's Workstation	WS-07
Eva's Workstation IP	192.0.2.27
Sam's Workstation	WS-08
Sam's Workstation IP	192.0.2.28
Suspicious IP	198.51.100.17
The source IP does not match Eva's workstation IP, the approved SSH gateway, or the approved backup service.
5. Conclusion and Escalation
Element	Conclusion
Incident type	Suspicious SSH Authentication
Suspected attack	Brute-Force Attack
Target account	eva
Target server	lab01
Source IP	198.51.100.17
Failed attempts	5
Successful logins	1
First failed attempt	09:02:01 UTC
Successful login time	09:03:10 UTC
Time before success	1 min 09 sec
Source authorization	Not approved
Severity	HIGH
Decision	Escalate to Tier 2
Five failed login attempts were followed by a successful login from an unapproved IP address within 1 minute and 9 seconds.
Based on these findings, I suspect a brute-force attack and possible account compromise. I recommend escalating the incident to Tier 2 for further investigation.
