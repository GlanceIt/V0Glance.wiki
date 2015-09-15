#### Open EC2 instance port: 

1. Go to the Security Group settings in the left hand navigation (AWS EC2 Console)
2. Find the Security Group that your instance is apart of (from instance details)
3. Click on Inbound Rules
4. Use the drop down and add a new "Custom TCP Rule"
5. Click save and enjoy

#### Make your nodejs app run on startup
1. sudo vi /etc/init/node.conf 
2. Add one of the following under "script": 
* exec /usr/bin/nodejs /home/ubuntu/GlanceApp/routes/index.js
* exec /usr/local/bin/node /home/ubuntu/BasicWebapp/bin/www
3. Run "sudo start node" or reboot