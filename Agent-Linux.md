Install  and configure the Agent Linux

	1. Vi /etc/yum.repos.d/wazuh.repo
[wazuh_repo]
gpgcheck=1
gpgkey=https://packages.wazuh.com/key/GPG-KEY-WAZUH
enabled=1
name=RHEL-$releasever - Wazuh
baseurl=https://packages.wazuh.com/yum/rhel/$releasever/$basearch
protect=1


	2. yum install wazuh-agent

	3. /var/ossec/bin/manage_agents
	Choose I to import the key below
	

MDAxIENlbnRPUzctQWdlbnRzLUhJRFMtT1NTRUMtQWdlbnQgNTQuMjE4LjY3Ljg2IDRhNjY3YWFlNjVhYTczZDhmYmM4YjRkNzZmODc4Y2NmYjBiNWE0OWJjMTM1ZjJkYjJjOTJhNDc2YTRkYWM2OTA=

	4. Edit the vi /var/ossec/etc/ossec.conf
	Add
	<ossec_config>
  <client>
    <server-ip>34.209.125.86</server-ip>
  </client>

Restart the Agent /var/ossec/bin/ossec-control restart