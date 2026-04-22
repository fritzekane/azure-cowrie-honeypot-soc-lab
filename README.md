# Azure Cowrie Honeypot SOC Lab

## Overview
This project simulates a real-world SOC (Security Operations Center) scenario by deploying a Cowrie SSH honeypot on an Azure Linux VM to capture and analyze attacker activity.

## Key Outcomes
- Deployed an SSH honeypot (Cowrie) on Azure
- Captured real attacker login attempts and commands
- Ingested logs into Azure Log Analytics
- Created detection queries using KQL
- Simulated SOC monitoring and investigation workflow

## Technologies Used
- Microsoft Azure (VM, NSG, Log Analytics, DCR)
- Cowrie Honeypot
- KQL (Kusto Query Language)
- Linux (Ubuntu)
- Git & GitHub

## Objectives

- Capture attacker behavior
- Collect logs in Azure Log Analytics
- Analyze malicious activity
- Demonstrate cloud security monitoring

---

## Architecture

- Azure Virtual Machine (Linux)
- Cowrie Honeypot (SSH on port 2222)
- Azure Log Analytics Workspace
- Data Collection Rule (DCR)
- Custom Log Table (cowrie\_CL)

---


## Setup Summary

1. Deployed Azure VM (North Europe)

2. Installed Cowrie honeypot

3. Configured Network Security Group (port 2222 open)

4. Created Log Analytics Workspace

5. Created Custom Log Table

6. Configured Data Collection Rule (DCR)

7. Connected VM to DCR


---

## Attack Simulation

Simulated attacker activity using SSH:

bash ssh root@<public-ip> -p 2222 



Commands executed:

- whoami
- touch lesson.txt
- ls
- cat lesson.txt
- pwd

---

## Log Collection

Logs are collected in:

- Log Analytics Workspace
- Custom table: cowrie_CL
- src\_ip
- eventid
- timestamp
- command executed
  
---

## Security Insights

- Attackers attempt basic enumeration commands
- Sessions are logged with full interaction visibility
- Useful for detecting brute force and lateral movement patterns

---

## Key Skills Demonstrated

- Azure cloud security
- Log ingestion \& monitoring
- Microsoft Sentinel fundamentals
- Threat detection concepts (MITRE ATT\&CK aligned)

- SOC workflow simulation

---


## Project Structure

- setup → Installation & configuration steps
- azure → Azure configuration details
- logs → Sample attack logs
- screenshots → Evidence
- architecture → Diagrams

---

## Future Improvements

- Integrate Microsoft Sentinel for alerting
- Create detection rules
- Automate response (SOAR)

## Setup Summary

## Attack Analysis

### Brute Force Attempts
Multiple login attempts were observed from the same IP address targeting different usernames.

**Detection (KQL):**
kql
Cowrie_CL
| summarize count() by src_ip_s
| order by count_ desc

## Insight
This behaviour indicates a brute-force attack where an attacker tries multiple credentials. 
This aligns with MITRE ATT&CK techniques T1110 (Brute Force)

## Detection & Alerting (Microsoft Sentinel)

### Example Detection Rule: Brute Force Activity

**Detection (KQL):**
```kql
Cowrie_CL
| summarize count() by src_ip_s
| where count_ > 10
```

**Description:**
Triggers an alert when an IP address generates more than 10 login attempts, indicating potential brute-force activity.

**MITRE ATT&CK Mapping:**
- T1110 – Brute Force

**Response:**
This alert would be investigated in Microsoft Sentinel, where an incident is created and analyzed by SOC analysts. Further actions may include blocking the IP or monitoring for continued activity.
