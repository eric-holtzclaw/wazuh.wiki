Install  and configure the Agent OSX

	1. Download https://documentation.wazuh.com/current/installation-guide/packages-list/index.html
	Right click and Open (don't double click)

	2. Sudo chmod -R 777 /Library/Ossec/

	3. Sudo /Library/Ossec/bin/manage_agents
	Choose I to import the key below
	xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

	4. Edit the sudo vi /Library/Ossec/etc/ossec.conf
	Add
	<ossec_config>
  <client>
    <server-ip>34.209.125.86</server-ip>
  </client>
	
Restart the Agent sudo /Library/Ossec/bin/ossec-control restart