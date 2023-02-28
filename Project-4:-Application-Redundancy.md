# Application Redundancy

## Network Setup
![image](https://user-images.githubusercontent.com/56058382/221911244-45177857-2772-4d3d-abb6-e387555b02a0.png)


## Set up db1, db2, db3
* They are all Ubuntu machines
Configure the correct IP addresses in /etc/netplan/00-installer...:  
![image](https://user-images.githubusercontent.com/56058382/221914925-98792d04-9a04-4108-a2c5-9f389cefdfb0.png)  
* Remember to use the command `sudo netplan apply` after editing configuration file
* Install mariadb on all machines with: `sudo apt-get install mariadb-server`
* Start the service: `systemctl start mariadb`
* Install mysql on each database: `mysql_secure_installation` 

### Configure the first node

### Configure the second node

### Configure the third node




