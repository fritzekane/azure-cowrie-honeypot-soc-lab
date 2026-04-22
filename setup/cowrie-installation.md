\# Cowrie Honeypot Installation



\## Objective

Install and configure Cowrie SSH honeypot on an Azure Linux VM to capture attacker activity.



\---



\## System Preparation



Update system packages:



&#x20;sudo apt update \&\& sudo apt upgrade -y 



Install required dependencies:



&#x20;sudo apt install git python3 python3-venv python3-pip -y 



\---



\## Clone Cowrie Repository



&#x20;git clone https://github.com/cowrie/cowrie.git 

&#x20;cd cowrie 



\---



\## Setup Virtual Environment



&#x20;python3 -m venv cowrie-env source cowrie-env/bin/activate 



\---



\## Install Requirements



&#x20;pip install --upgrade pip pip install -r requirements.txt 



\---



\## Configuration



Copy default configuration:



&#x20;cp etc/cowrie.cfg.dist etc/cowrie.cfg 



Edit configuration file if needed:



&#x20;nano etc/cowrie.cfg 



\---



\## Starting Cowrie (Twistd Method)



Cowrie runs using Twisted framework:



&#x20;bin/cowrie start 



If using manual startup:



&#x20;twistd -n cowrie 



\---



\## Verify Service



Check if Cowrie is listening:



&#x20;ss -tulnp | grep 2222 



Expected:

\- Port 2222 open

\- Cowrie process running



\---



\## Log Location



Cowrie logs are stored in:



&#x20;\~/cowrie/var/log/cowrie/ 



Key files:

\- cowrie.json

\- cowrie.log



\---



\## Testing the Honeypot



From local machine:



&#x20;ssh root@<public-ip> -p 2222 



\---



\## Outcome



\- Cowrie successfully deployed

\- SSH honeypot active on port 2222

\- Attacker interactions captured and logged

