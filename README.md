\# Azure Cowrie Honeypot SOC Lab



\## Overview

This project simulates a real-world SOC (Security Operations Center) scenario using a Cowrie SSH honeypot deployed on an Azure virtual machine.  



The objective is to:

\- Capture attacker behavior

\- Collect logs in Azure Log Analytics

\- Analyze malicious activity

\- Demonstrate cloud security monitoring



\---



\## Architecture

\- Azure Virtual Machine (Linux)

\- Cowrie Honeypot (SSH on port 2222)

\- Azure Log Analytics Workspace

\- Data Collection Rule (DCR)

\- Custom Log Table (cowrie\_CL)



\---



\## Setup Summary

1\. Deployed Azure VM (North Europe)

2\. Installed Cowrie honeypot

3\. Configured Network Security Group (port 2222 open)

4\. Created Log Analytics Workspace

5\. Created Custom Log Table

6\. Configured Data Collection Rule (DCR)

7\. Connected VM to DCR



\---



\## Attack Simulation

Simulated attacker activity using SSH:

bash ssh root@<public-ip> -p 2222 



Commands executed:

\- whoami

\- touch lesson.txt

\- ls

\- cat lesson.txt

\- pwd



\---



\## Log Collection

Logs are collected in:

\- Log Analytics Workspace

\- Custom table: cowrie\_CL



Sample fields:

\- src\_ip

\- eventid

\- timestamp

\- command executed



\---



\## Security Insights

\- Attackers attempt basic enumeration commands

\- Sessions are logged with full interaction visibility

\- Useful for detecting brute force and lateral movement patterns



\---



\## Key Skills Demonstrated

\- Azure cloud security

\- Log ingestion \& monitoring

\- Microsoft Sentinel fundamentals

\- Threat detection concepts (MITRE ATT\&CK aligned)

\- SOC workflow simulation



\---



\## Project Structure

\- setup/ → Installation \& configuration steps

\- azure/ → Azure configuration details

\- logs/ → Sample attack logs

\- screenshots/ → Evidence

\- architecture/ → Diagrams



\---



\## Future Improvements

\- Integrate Microsoft Sentinel for alerting

\- Create detection rules

\- Automate response (SOAR)

