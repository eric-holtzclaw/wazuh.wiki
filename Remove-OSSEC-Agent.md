#Remove Agent check  
rpm -qa | grep osse  
#Remove Agent  
rpm -e ossec-hids-2.9.0-49.el7.art.x86_64 ossec-hids-server-2.9.0-49.el7.art.x86_64  
#install with assume yes  
yum install wazuh-agent -y  