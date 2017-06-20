#RPM install    
sudo yum install openscap-scanner -y  
#in ossec.conf change  
#<wodle name="open-scap">    
#<disabled>yes</disabled>  
#Manager restart  
/var/ossec/bin/ossec-control restart  
#Agents ALL restart  
/var/ossec/bin/agent_control -R -a  
