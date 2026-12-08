# SSH Brute-Force Attack Detection & Investigation

## About the Project

Built a hands-on cybersecurity lab combining SSH brute-force simulation and SIEM-based endpoint security monitoring. Used **Hydra** to test SSH authentication against a Windows 10 VM and explored **Wazuh SIEM** for Windows endpoint monitoring, vulnerability assessment, and security configuration analysis.

## Tools & Technologies

- **SIEM:** Wazuh v4.14.8, Wazuh Agent
- **Attack Simulation:** Kali Linux, Hydra v9.7
- **Target:** Windows 10 VM, OpenSSH Server
- **Security Frameworks:** MITRE ATT&CK, PCI DSS
- **Assessment:** Vulnerability Detection, SCA, FIM

## Key Activities & Findings

**1. SSH Brute-Force Simulation**
- Performed SSH authentication testing using Hydra with custom username and password wordlists.
- Tested multiple credential combinations against the Windows SSH server.
- Successfully identified and validated one set of lab credentials.
- Observed SSH authentication failures and connection resets.

**2. Security Event Monitoring**
- Analyzed Windows event logs using Wazuh Discover.
- Observed **498 log hits within 30 minutes**.
- Examined event sources, timestamps, and event details.

**3. Vulnerability Detection**

Identified **18 vulnerability findings** on the monitored endpoint.

Severity    Count 

Critical      1 
High          7 
Medium        6 
Low           4 

**4. Security Configuration Assessment (SCA)**

Assessed Windows security settings against a CIS benchmark using Wazuh.

- Passed: 124 checks
- Failed: 350 checks
- Not Applicable: 8
- Assessment Score: **26%**

**5. MITRE ATT&CK, PCI DSS & FIM**
- Explored MITRE ATT&CK tactic mappings, including Initial Access, Persistence, Privilege Escalation, Defense Evasion, and Impact.
- Reviewed PCI DSS compliance mappings.
- Verified Wazuh agent connectivity, system inventory, and File Integrity Monitoring capabilities.

## Key Learnings

- SSH authentication testing and brute-force attack behaviour.
- SIEM monitoring and Windows event log analysis.
- Vulnerability identification and security assessment.
- MITRE ATT&CK mapping and compliance monitoring.
- Endpoint security investigation and FIM.

## Future Improvements

- Integrate SSH authentication logs with Wazuh.
- Develop custom brute-force detection rules.
- Investigate and remediate identified vulnerabilities.
- Improve endpoint security configurations.
- Generate and investigate security alerts.

## Conclusion

Gained practical exposure to offensive security testing, SIEM monitoring, vulnerability assessment, and endpoint investigation, strengthening my understanding of real-world SOC workflows.

*Built as part of my hands-on cybersecurity learning journey.*
