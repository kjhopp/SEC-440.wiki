# Wireguard Lab
> For this first lab,  plan to research Wireguard VPN and install it on peer systems. The goal is to secure and hide both ssh and http session traffic between between EC2 and a LAN host 
The reference architecture shown below will illustrate both a traditional connection between hosts as well as one through the Wireguard VPN. 
This lab will illustrate how wireguard can be used to secure traffic across an untrusted network. 

## Build Procedures

**AWS Ubuntu Peer**  
- We are using the AWS Learner Lab that is available through Canvas
- Launch a Ubuntu 22.04 Free-Tier Instance and use the following specifics:
  - t2 micro
  - default instance details
- Record what was used for security group, vpc, subnet, ipv4 DNS
- Create a keypair and upload it to xubuntu-lan
- Launch the instance and connect to xubuntu-lan using the following keys 
  - Key should not be wide open so use the following commands: `chmod 400 Desktop/labuser.pem` `ssh-i Desktop/labuser.pem ubuntu@[your address].amazonaws.com`
  
** Wireguard VPN Installation and Configuration**  
- Install wireguard on aws ubuntu-peer and xubuntu-lan
  - `sudo apt-get update`
  - `sudo apt-get install wireguard`
- Create key pairs 




Sources:
[AWS SSH Connection](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)