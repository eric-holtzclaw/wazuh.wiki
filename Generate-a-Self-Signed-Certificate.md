#this is PEM to start  
openssl req -newkey rsa:2048 -nodes -keyout domain.key -x509 -days 1095 -out domain.crt  
#cat domain.crt  
#cat domain.key  