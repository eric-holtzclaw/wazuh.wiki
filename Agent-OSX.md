# Install and configure the Agent OSX

#Download https://documentation.wazuh.com/current/installation-guide/packages-list/index.html  
#Right click and Open (don't double click)  
sudo chmod -R 777 /Library/Ossec/  
sudo /Library/Ossec/bin/manage_agents  
#Choose I to import the key below  
xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx  
sudo vi /Library/Ossec/etc/ossec.conf  
# add manager IP   <server-ip>54.212.193.255</server-ip>  

#Restart the Agent  
sudo /Library/Ossec/bin/ossec-control restart  