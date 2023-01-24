# Project 1 - Network Redundancy

## IP Address Configuration
### vyos1
> **eth0 WAN** -- 10.0.17.22/24  
> **eth1 LAN** -- 10.0.5.2/24
### vyos2
> **eth0 WAN** -- 10.0.17.82/24  
> **eth1 LAN** -- 10.0.5.3/24
### web01
> **LAN** -- 10.0.5.100/24  
### xubuntu-wan
> **WAN** -- 10.0.17.52  
## xubuntu-lan
> **LAN** -- 10.0.5.6
UPDATE

## Architecture
![image](https://user-images.githubusercontent.com/56058382/212970329-63954ac0-e86c-480e-8e68-7caa55f2d2fa.png)

## Configure vyos1 and vyos2
* set network adapters on both to WAN on network adapter 1 and LAN on network adapter 2
* delete DHCP interfaces on all ports
* set hostname `configure, set system host-name vyos1-katie or vyos2-katie, commit, save, exit`
* delete dhcp configuration from eth0 and eth1
* set interfaces to correct IP address -- `configure, set interfaces ethernet eth0 description SEC350-WAN, commit, save`-- do the same for the other interfaces and it should look like this
* `set interfaces ethernet ethX address IPADDRESS/MASK` and should look like this:
  ![image](https://user-images.githubusercontent.com/56058382/188518300-a11cbcc8-c80e-469e-901c-047fce5dc2b0.png)

## Gateway and DNS
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* `set system name-server 10.0.17.2`
* `commit`
* `save`
* vyos1 and vyos2 should now be able to ping google.com

## Configuring vyos1 and vyos2 for NAT and DNS Forwarding on vyos1 and vyos2
* `configure`
* `set nat source rule 10`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 10.0.5.0/24`
* `set nat source rule 10 translation address masquerade`
* `commit`
* `save`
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

## Setting Up VRRP
* Minimal Configuration  
> **eth1**  
> `set high-availability vrrp group Foo vrid 10 `  
> `set high-availability vrrp group Foo interface eth0`  
> `set high-availability vrrp group Foo address 10.0.17.100`  
> **eth2**   
> `set high-availability vrrp group Foo vrid 10`  
> `set high-availability vrrp group Foo interface eth1`  
> `set high-availability vrrp group Foo address 10.0.6.1`  
* Set Priority -- higher for master and lower for other
> `set high-availability vrrp group Foo priority 200`



