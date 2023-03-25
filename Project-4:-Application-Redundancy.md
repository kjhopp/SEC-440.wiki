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
![image](https://user-images.githubusercontent.com/56058382/221933043-2c774c8c-67b4-42dc-a102-b5ebf4c57d02.png)  


### Configure the second node
![image](https://user-images.githubusercontent.com/56058382/221932941-1150d8f0-92c3-44ae-889d-2936dcecc4bb.png)   


### Configure the third node
![image](https://user-images.githubusercontent.com/56058382/221933104-95f31040-0f08-4e41-b34c-7be1c914b731.png)  


# Sources
[MariaDB Clustering](https://cloudinfrastructureservices.co.uk/how-to-setup-mariadb-clustering-on-ubuntu-20-04/)  
[Galera Configuration](https://adamtheautomator.com/proxysql/)

# Availability and Redundancy Security Reflection
> With our current setup and this being a classroom setting it is difficult to create a perfectly secure network. These are some problems I see with our setup and some solutions that may fix these issues. 

**Problem 1**: Using Google Authenticator for MFA. This happened to me -- I switched phones and forgot my Google Authenticator password for the account I was using and had issues logging in. 

**Solution 1**: Having a multi-factor authentication is great for security purposes but I think that if this were to be used in a larger scale we should use a MFA that does not rely solely on personal devices. 

***

**Problem 2**: Using vyos as our firewall with no other anti-virus or EDR solution on top of that. 

**Solution 2**: Put in place an EDR or Antivirus to protect against more potential threats. This can be Sophos, CrowdStrike or just a free antivirus like we researched and implemented for our Linux boxes. But having that insight with an EDR solution will help protect the system further. 

***

**Problem 3**: Using VRRP for our network to create virtual IP addresses. There is a VRRP Attack that is detailed [here](http://www.og150.com/assets/VRRP%20(Virtual%20Router%20Redundancy%20Protocol)%20Attack.pdf)

**Solution 3**: One way to mitigate this si to use MD5 authentication for VRRP and make sure that the configuration file is encrypted as well. 



