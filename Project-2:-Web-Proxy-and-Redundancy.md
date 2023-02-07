# Project 2: Web Proxy and Redundancy

## Current Networking
ADD NEW

### vyos1
> **eth0 WAN** -- 10.0.17.22/24  
> **eth1 LAN** -- 10.0.5.2/24
### vyos2
> **eth0 WAN** -- 10.0.17.82/24  
> **eth1 LAN** -- 10.0.5.3/24
### web01
> **LAN** -- 10.0.5.100/24 
> **WAN Virtual IP** -- 10.0.17.112 
### xubuntu-wan
> **WAN** -- 10.0.17.52  
## xubuntu-lan
> **LAN** -- 10.0.5.6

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
**Set IPs with netplan**
Edit the file: `/etc/netplan/00-installer-config.yaml`  
ha1:  
![image](https://user-images.githubusercontent.com/56058382/217150315-903b8756-75ff-40f0-a50a-b0142cd036c8.png)  
ha2:  
![image](https://user-images.githubusercontent.com/56058382/217150374-c885f0b0-ad3d-47b1-bb81-8417075ad739.png)   
Apply changes with: `sudo netplan apply`  

**HAProxy**
Install HAProxy: `sudo apt install haproxy`  
Edit the following file: `/etc/haproxy/haproxy.cfg`  
ha1:  
![image](https://user-images.githubusercontent.com/56058382/217152256-c6def855-9faa-4580-850c-5cff6c63f9c6.png)  
ha2:  
![image](https://user-images.githubusercontent.com/56058382/217152333-ea610eb0-e842-495a-89d3-2b7e8491ed59.png)  

**Keepalived**
Make sure everything is updated with `sudo apt-get update`  
Install keepalived: `apt-get install keepalived`  
Edit the file: `/etc/keepalived/keepalived.conf`  
ha1:  
![image](https://user-images.githubusercontent.com/56058382/217151130-6e8ac477-1f63-4180-abeb-77e13c002656.png)  
ha2:   
![image](https://user-images.githubusercontent.com/56058382/217151184-b9beda56-53b7-4d53-939b-e92e82bb8468.png)  
Enable keepalived: `systemctl enable keepalived`  
Start keepalived: `systemctl start keepalived` 

**Add port forwarding**
On vyos1-katie and vyos2-katie change the nat destination rule to this: `set nat destination rule 10 translation address 10.0.17.112`  

## Testing
1. On xubuntu-wan, curl your vyos virtual IP address.  This should take you to the active web server via a fully redundant link.  
2. Bring down the active router  
3. Repeat the curl test  
4. Bring down the active web server   
5. Repeat the curl test  
6. Bring down the active proxy server  
7. Repeat the curl test  


## Configuration Files
> [Project 2 Configuration Files](https://github.com/kjhopp/SEC-440/tree/main/project2)

## Sources
[Apache Web Server](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7)  
[Keepalived](https://tecadmin.net/setup-ip-failover-on-ubuntu-with-keepalived/)  
[Haproxy on Ubuntu](https://upcloud.com/resources/tutorials/haproxy-load-balancer-ubuntu)  