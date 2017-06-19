Welcome to the wazuh wiki!

Manager
systemctl status wazuh-manager
systemctl restart wazuh-manager

API 
systemctl status wazuh-api

List Agents
/var/ossec/bin/agent_control -l

Manually Add Agents
/var/ossec/bin/manage_agents

	1. Choose A to Add an Agent
	Need a Name
	Need a IP in a Datacenter and use any for OSX a laptop
	Or use a CIDR block
	Pick automatic ID next in line 001

	2. Choose E to extract a Key 
	Pick automatic ID in line like 001


**LOGS** /var/ossec/logs/ tail -f ossec.log