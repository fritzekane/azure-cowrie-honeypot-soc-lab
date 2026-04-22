\# Azure VM Setup (Honeypot Deployment)



\## Objective

Deploy a Linux virtual machine in Azure to host the Cowrie SSH honeypot.



\---



\## Azure Configuration



\- Subscription: Azure Subscription 1  

\- Resource Group: honeypot-lab-rg  

\- Region: North Europe  

\- VM Name: honeypot-vm  

\- Operating System: Ubuntu Linux  

\- Size: Standard B1s  



\---



\## Networking Configuration



\- Public IP assigned

\- Network Security Group (NSG) configured



\### Inbound Rules:

\- Port 22 (SSH) → For admin access  

\- Port 2222 (TCP) → Cowrie honeypot SSH  



\---



\## Security Considerations



\- Open ports intentionally exposed for honeypot simulation

\- VM is isolated for monitoring malicious activity

\- No sensitive data hosted on the machine



\---



\## VM Access



Connected using:



bash ssh azurehoneypot@<public-ip> 



\---



\## Purpose of This Setup



\- Simulate real-world attack scenarios  

\- Capture attacker behavior  

\- Feed logs into Azure Log Analytics  



\---



\## Evidence



(See screenshots folder for VM deployment and NSG rules)

