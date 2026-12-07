# Windows Endpoint Security Monitoring Using Wazuh

## About the Project

I built a hands-on SIEM lab using **Wazuh** to monitor my Windows 11 system and explore how security teams identify, investigate, and assess endpoint security issues.

## Tools Used
- Wazuh SIEM v4.14.8
- Windows 11
- Wazuh Agent
- MITRE ATT&CK
- PCI DSS
- Vulnerability Detection, SCA & FIM

## My Findings

**1. Security Event Monitoring**
- Analyzed Windows event logs using Wazuh Discover.
- Observed 498 log hits within a 30-minute window.
- Explored event sources, timestamps, and log details.

**2. Vulnerability Detection**

Identified 18 vulnerability findings on my endpoint:

Severity   Count 

Critical     1 
High         7 
Medium       6 
Low          4 

**3. Security Configuration Assessment**

Assessed Windows security settings against a CIS benchmark.

- Passed: 124 checks
- Failed: 350 checks
- Not Applicable: 8
- Assessment Score: 26%

**4. MITRE ATT&CK & PCI DSS**

Explored MITRE ATT&CK tactic mappings, including Defense Evasion, Privilege Escalation, Persistence, Impact, and Initial Access. Also reviewed PCI DSS control mappings in the Wazuh dashboard.

**5. Endpoint Monitoring & FIM**

Verified agent connectivity, reviewed system inventory, and explored File Integrity Monitoring.

## What I Learned

- Working with SIEM dashboards and Windows event logs.
- Identifying and classifying vulnerabilities.
- Understanding endpoint security assessments.
- Exploring MITRE ATT&CK and compliance mappings.
- Monitoring endpoint security through Wazuh.

## What's Next?

- Investigate and fix identified vulnerabilities.
- Improve endpoint security configurations.
- Test File Integrity Monitoring.
- Generate security events and investigate alerts.
- Experiment with custom Wazuh detection rules.

## Conclusion

This project gave me practical experience with Wazuh and helped me understand how endpoint monitoring, vulnerability assessment, and security analysis work in a SOC environment.

*Built as part of my hands-on cybersecurity learning journey.*
