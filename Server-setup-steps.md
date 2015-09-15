#### Open EC2 instance port: 

1. Go to the Security Group settings in the left hand navigation (AWS EC2 Console)
2. Find the Security Group that your instance is apart of (from instance details)
3. Click on Inbound Rules
4. Use the drop down and add a new "Custom TCP Rule"
5. Click save and enjoy

#### Auto start nodejs app on startup
1. Create a /etc/init/node.conf file using [this example] (http://excellencemagentoblog.com/blog/2014/06/10/amazon-ec2-nodejs/).
2. Add one of the following under "script": 
* exec /usr/bin/nodejs /home/ubuntu/GlanceApp/routes/index.js
* exec /usr/local/bin/node /home/ubuntu/BasicWebapp/bin/www
3. Run "sudo start node" to test it (check log from /var/log/node for errors)
4. After restart this should get started automatically

Sample:
 `start on runlevel [2345]
stop on runlevel [06]


respawn
respawn limit 99 5
#respawn is used to start the nodejs again, even if it fails.

env NODE_ENV=development

#script to start before actual script, pre script
pre-start script
#cd /home/etech/public_html/pricegenie.in/  #directory where my script is present
#exec /usr/bin/sudo /usr/bin/git pull -u origin master
#so that i get latest version of my code always
end script

script
#export HOME="/home/bitnami"
#exec /usr/bin/sudo /opt/bitnami/nodejs/bin/node /home/etech/public_html/pricegenie.in/node/category.js letsdance >> /var/log/pg.log 2>&1
#exec /usr/bin/nodejs /home/ubuntu/GlanceApp/routes/index.js
exec /usr/local/bin/node /home/ubuntu/BasicWebapp/bin/www
#exec /usr/bin/nodejs /home/ubuntu/node-js-sample/index.js

end script
` 

#### Auto start MongoDB daemon on startup
1. Edit /etc/mongod.conf and change the dbpath to the path of the data folder in your app (~/BasicWebapp/data here)
2. Run "sudo chown -R mongodb <dbpath>" and "sudo chgrp -R mongodb <dbpath>" ([found here](http://stackoverflow.com/a/22623543)). This makes all the files in the data dp folder accessible by mongodb. 