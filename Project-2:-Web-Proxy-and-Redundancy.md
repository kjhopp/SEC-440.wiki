# Project 2: Web Proxy and Redundancy

## Project Plan
1. Add Web02 -- 10.0.5.101 address
2. Set up OPT network -- group C
3. Update vyos1 and vyos2 to support ha
3. Set up ha1 and ha1 - virutal ip 10.0.6.10 - listen on port 80
4. keepalived on ha1 and ha2

## Configure web02 and HTTP
Set IP address to 10.0.5.101/24 with `nmtui`  
Should be able to ping 8.8.8.8  
Install HTTP with:   
> `yum install httpd`  
> `systemctl start httpd`  
> `systemctl enable httpd.service`  

Create a webpage by editing: `/var/www/html/index.html`  
Put "web02-katie" in the file  
It should now look like this:  
![image](https://user-images.githubusercontent.com/56058382/217148434-218190f9-cb82-4822-885c-c34425ccce1f.png)  

## Setting up OPT Network
**Add the interfaces:  **
> `set interfaces ethernet eth2 address 10.0.6.2/24` on vyos1  
> `set interfaces ethernet eth2 address 10.0.6.3/24` on vyos2  
> `set interfaces ethernet eth2 description "OPT"`  

Make sure to reboot after this

**Set up DNS forwarding**
> `set service dns forwarding listen-address 10.0.6.1`
> `set service dns forwarding allow-from 10.0.6.0/24`

**Set up NAT**  
> `set nat source rule 20 description "NAT OPT-WAN"`  
> `set nat source rule 20 outbound-interface eth0`  
> `set nat source rule 20 source address 10.0.6.0/24`  
> `set nat source rule 20 translation address masquerade`  

**Set up VRRP**
Configure vyos1-katie:  
> `set high-availability vrrp group C hello-source-address 10.0.6.2`  
> `set high-availability vrrp group C interface eth2`  
> `set high-availability vrrp group C peer-address 10.0.6.3`  
> `set high-availability vrrp group C priority 100`  
> `set high-availability vrrp group C address 10.0.6.1/24`  
> `set high-availability vrrp group C vrid 102`  

Configure vyos2-katie:
> `set high-availability vrrp group C hello-source-address 10.0.6.3`  
> `set high-availability vrrp group C interface eth2`  
> `set high-availability vrrp group C peer-address 10.0.6.2`  
> `set high-availability vrrp group C priority 50`  
> `set high-availability vrrp group C address 10.0.6.1/24`  
> `set high-availability vrrp group C vrid 102` 

**[vyos1 and vyos2 configuration]()**

## Configure ha1-katie and ha2-katie

## Sources
[Apache Web Server](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7)  
[Keepalived](https://tecadmin.net/setup-ip-failover-on-ubuntu-with-keepalived/)  
[Haproxy on Ubuntu](https://upcloud.com/resources/tutorials/haproxy-load-balancer-ubuntu)  