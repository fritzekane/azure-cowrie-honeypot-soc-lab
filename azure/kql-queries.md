\# KQL Queries (Log Analysis)



\## Objective

Analyze Cowrie honeypot logs using Kusto Query Language (KQL) in Azure Log Analytics.



\---



\## View All Logs



kql id="kql1" cowrie\_CL | limit 10 



\---



\## Top Attacker IPs



kql id="kql2" cowrie\_CL | where src\_ip != "" | summarize count() by src\_ip | sort by count\_ desc 



\---



\## Failed Login Attempts



kql id="kql3" cowrie\_CL | where eventid == "cowrie.login.failed" 



\---



\## Commands Executed by Attackers



kql id="kql4" cowrie\_CL | where eventid == "cowrie.command.input" 



\---



\## Session Activity



kql id="kql5" cowrie\_CL | where eventid contains "session" 



\---



\## Timeline of Attacks



kql id="kql6" cowrie\_CL | summarize count() by bin(TimeGenerated, 5m) | sort by TimeGenerated desc 



\---



\## Key Insights



\- Attackers attempt basic reconnaissance commands

\- Multiple failed logins indicate brute-force behavior

\- Sessions provide full visibility into attacker actions



\---



\## Security Value



\- Enables threat hunting

\- Supports detection engineering

\- Provides visibility into attacker TTPs (MITRE ATT\&CK)

