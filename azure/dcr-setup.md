\# Data Collection Rule (DCR) Configuration



\## Objective

Configure a Data Collection Rule (DCR) to collect Cowrie honeypot logs and send them to Azure Log Analytics.



\---



\## What is a DCR?



A Data Collection Rule (DCR) defines:

\- What data to collect

\- Where to collect it from

\- Where to send it (destination)



\---



\## Components Used



\- Data Collection Rule: cowrie-dcr  

\- Data Collection Endpoint (DCE): cowrie-dce  

\- Target Resource: honeypot-vm  

\- Destination: Log Analytics Workspace (honeypot-logs)  



\---



\## Data Source Configuration



Configured a custom JSON log source:



\- Type: Custom JSON Logs  

\- File Path:  



bash /home/azurehoneypot/cowrie/var/log/cowrie/cowrie.json 



\---



\## Data Flow



1\. Cowrie generates logs (JSON format)  

2\. DCR reads logs from file path  

3\. Logs are sent to Log Analytics  

4\. Stored in custom table: cowrie\_CL  



\---



\## Resource Association



The DCR was associated with:



\- Virtual Machine: honeypot-vm  



This enables the VM to send logs to Azure Monitor.



\---



\## Key Observation



Initially, the table was empty because:

\- No active log generation

\- No attacker interaction



After simulating SSH attacks:

\- Logs started appearing in Log Analytics



\---



\## Outcome



\- DCR successfully configured  

\- Log ingestion working  

\- Cowrie logs flowing into Azure  



\---



\## Security Value



\- Enables centralized log collection  

\- Supports detection and investigation  

\- Forms foundation for SIEM (Microsoft Sentinel) and SOAR automation



\---



\## Troubleshooting

&#x20;- Table initially showed 0 records

&#x20;- Resolved by generating live attack traffic

