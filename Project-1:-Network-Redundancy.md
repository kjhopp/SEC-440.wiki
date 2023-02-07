# Project 1 - Network Redundancy  
> In this lab we will be implementing two vyos systems and using VRRP to achieve redundancy

## IP Address Configuration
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

## Architecture
![image](https://user-images.githubusercontent.com/56058382/212970329-63954ac0-e86c-480e-8e68-7caa55f2d2fa.png)

## Configure vyos1 and vyos2
* set network adapters on both to WAN on network adapter 1 and LAN on network adapter 2
* delete DHCP interfaces on all ports
* set hostname `configure, set system host-name vyos1-katie or vyos2-katie, commit, save, exit`
* set interfaces to correct IP address -- `configure, set interfaces ethernet eth0 description SEC350-WAN, commit, save`-- do the same for the other interfaces and it should look like this
* `set interfaces ethernet ethX address IPADDRESS/MASK` and should look like this:
  ![image](https://user-images.githubusercontent.com/56058382/188518300-a11cbcc8-c80e-469e-901c-047fce5dc2b0.png)

## Gateway and DNS
> `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`  
> `set system name-server 10.0.17.2`   
> `commit`  
> `save`  

**vyos1 and vyos2 should now be able to ping google.com**

## Configuring vyos1 and vyos2 for NAT and DNS Forwarding on vyos1 and vyos2
> `configure`  
> `set nat source rule 10`  
> `set nat source rule 10 outbound-interface eth0`  
> `set nat source rule 10 source address 10.0.5.0/24`  
> `set nat source rule 10 translation address masquerade`  
* this should look like:  
 ![image](https://user-images.githubusercontent.com/56058382/212972362-95036d16-89ba-4887-a317-026a880cbb0d.png)  
* now web01 should be able to ping by IP but not hostname

## Getting Access to web01
* We do not have the root password for this CentOS machine and we will reset it by changing the root password from single user mode
* Reboot the machine and when it gets to this screen press **E**  
![image](https://user-images.githubusercontent.com/56058382/214338863-441b3e57-367b-44b5-9dac-7ec507685cc5.png)  
* Change the file from saying `rhgb quiet` to `init=/bin/bash`  
![image](https://user-images.githubusercontent.com/56058382/214339367-96bcf69b-514b-4577-b6d0-9d497b9065fe.png)  
* Press ctrl+x to exit and it will open with bash
* Check status of root partition by running: `mount | grep root`
* Change the root partition to all read-write permission so we can change the root password: `mount -o remount,rw /`
* See if root partition is mounted with read-write permission mode: `mount | grep root`
* Change root password with: `passwd root`
* Then we need to relabel the SELinux context: `touch /.autorelabel`
* Reboot: `touch /.autorelabel`
* Make sure to disable firewall -- `systemctl stop firewalld`

## Port Forwarding on vyos for web01 HTTP
To enable port forwarding use the following commands on vyos1 and vyos2:  
> `set nat destination rule 10 description 'http wan to web01'`  
> `set nat destination rule 10 destination port 80`  
> `set nat destination rule 10 inbound-interface eth0`  
> `set nat destination rule 10 protocol tcp`  
> `set nat destination rule 10 translation address 10.0.5.100`  

## SSH Port Forwarding on Web01
> `set nat destination rule 20 description 'ssh wan to web01`  
> `set nat destination rule 20 destination port 22`  
> `set nat destination rule 20 inbound-interface eth0`  
> `set nat destination rule 20 protocol tcp`  
> `set nat destination rule 20 translation address 10.0.5.100`  

## 2FA for SSH into web01
> `sudo yum install google-authenticator`  
> `sudo google-authenticator`  
 - use secret key on google authenticator app to set up with your phone  
 - answer yes to all questions  
 - allow openssh to use mfa  
> `sudo nano /etc/pam.d/sshd`  
* Add this to the bottom of the file  
> `auth required pam_authenticator.so`  
> `sudo nano /etc/ssh/sshd_config`  
> Comment out `ChallengeResponseAuthentication no` and uncomment `ChallengeResponseAuthentication yes`  
> `systemctl restart sshd.service`  

## Setting Up VRRP
* Group Policy -- Have vyos1 be the master and vyos2 to be the backup -- to do  this the priority needs to be higher on vyos1 than vyos2  

**vyos1**  

> `set high-availability vrrp group A hello-source-address 10.0.5.2`  
> `set high-availability vrrp group A interface eth1`  
> `set high-availability vrrp group A peer-address 10.0.5.3`   
> `set high-availability vrrp group A priority 50`   
> `set high-availability vrrp group A address 10.0.5.1/24`  
> `set high-availability vrrp group A vrid 100`  

**vyos2**

> `set high-availability vrrp group A hello-source-address 10.0.5.3`  
> `set high-availability vrrp group A interface eth1`  
> `set high-availability vrrp group A peer-address 10.0.5.2`   
> `set high-availability vrrp group A priority 25`   
> `set high-availability vrrp group A address 10.0.5.1/24`  
> `set high-availability vrrp group A vrid 100`  

**Important command to know: `run show vrrp`**

* Now we will set up VRRP for the WAN on vyos1 and vyos2

**vyos1**

> `set high-availability vrrp group B hello-source-address 10.0.17.22`  
> `set high-availability vrrp group B interface eth0`  
> `set high-availability vrrp group B peer-address 10.0.17.82`  
> `set high-availability vrrp group B priority 25`  
> `set high-availability vrrp group B address 10.0.17.112/24`  
> `set high-availability vrrp group B vrid 100`  

**vyos2**  

> `set high-availability vrrp group B hello-source-address 10.0.17.82`  
> `set high-availability vrrp group B interface eth0`  
> `set high-availability vrrp group B peer-address 10.0.17.22`  
> `set high-availability vrrp group B priority 25`  
> `set high-availability vrrp group B address 10.0.17.112/24`  
> `set high-availability vrrp group B vrid 101`  

**the command `run show vrrp` will show the current settings**  
![image](https://user-images.githubusercontent.com/56058382/215527816-17a10c5e-9dc9-454e-b2fe-9ce4aa5b8c16.png)  
![image](https://user-images.githubusercontent.com/56058382/215527918-52f6e97a-a611-4003-bd91-a62035b66d82.png)  

## Configurations
> [Configuration for Project 1](https://github.com/kjhopp/SEC-440/blob/main/Project1Configuration.txt)

## Reflection & Troubleshooting
> This lab was a good refresh from SEC-350 with some new things added on. My main issue normally has to do with vyos and ensuring I am not forgetting any configuration or assigning the wrong IP by accident to ethernet 1 as I did on vyos2 which caused many network issues. This also caused an issue with my VRRP configuration. That typo caused every other issue I had mainly looking up troubleshooting and referring to my SEC-350 GitHub for instructions on how to do things. I felt that this lab helped me get back into the headspace for the rest of the semester and I am ready to learn more and build off of this base setup. 

## Sources
> [VRRP](https://docs.vyos.io/en/latest/configuration/highavailability/index.html)  
> [Password Reset for CentOS](https://www.tecmint.com/reset-forgotten-root-password-in-centos-7-rhel-7/)  
> [2FA for CentOS 7](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7)  
> [My SEC-350 GitHub](https://github.com/kjhopp/sec-350)  

