\# Azure Log Analytics Setup



\## Objective

Configure Azure Log Analytics Workspace to collect and analyze Cowrie honeypot logs.



\---



\## Workspace Creation



\- Resource Group: honeypot-lab-rg  

\- Name: honeypot-logs  

\- Region: North Europe  



\---



\## Purpose



Azure Log Analytics is used to:

\- Store log data from the honeypot

\- Enable querying using KQL (Kusto Query Language)

\- Support security monitoring and analysis



\---



\## Custom Log Table



A custom table was created to ingest Cowrie logs:



\- Table Name: cowrie\_CL  

\- Data Type: JSON  



\---



\## Data Ingestion Method



Logs are ingested using:

\- Data Collection Rule (DCR)

\- Custom JSON log ingestion



\---



\## Example Log Fields



The following fields are collected:



\- eventid  

\- src\_ip  

\- timestamp  

\- message  

\- protocol  



\---



\## Querying Logs (KQL)



Example query:



kql cowrie\_CL | limit 10 



Filter by attacker IP:



kql cowrie\_CL | where src\_ip != "" | summarize count() by src\_ip 



\---



\## Outcome



\- Logs successfully ingested into Azure  

\- Custom table created and populated  

\- Able to query attacker activity using KQL  



\---



\## Security Value



\- Enables visibility into attacker behavior  

\- Supports detection of brute force and reconnaissance activity  

\- Forms the foundation for SIEM integration (Microsoft Sentinel)

