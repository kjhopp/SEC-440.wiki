## Pre-Lab Configuration

**AD01**  
- Set system to be on your LAN network through vCenter
- Go to `sconfig` on terminal and turn updates to manual, set time zone to EST, and set hostname to be AD01
- Set IP under settings - change adapter options - right click ethernet - ipv4 properties - change IP (10.0.5.5), subnet, default gateway (10.0.5.1) and DNS (10.0.5.1)
- To set hostname go to control panel -- system -- and change hostname to "AD01"
- Install AD/DS by using server manager and adding a user or feature
- Through Server Manager create domain called "katie.local" -- this will prompt a screen to make a Domain Admin and Domain User called KATIE

**FS01**  
- Had trouble joining the domain and having internet access -- looking into this

**WKS1**  
- Set system to be on your LAN network through vCenter
- Set IP addresses through adapter option setting in ethernet settings and set IP (10.0.5.8), hostname (WKS1), default gateway (10.0.5.5), DNS (10.0.5.1)
- Join katie.local domain after this and use Domain User from AD01

## Windows Admin Center

- Download Windows Admin Center on WKS1 on the Microsoft Website
- This should prompt the following website to pop up:  
![image](https://user-images.githubusercontent.com/56058382/234943214-bbc4d3ab-cba8-4843-9dd1-4e0b164e1f72.png)  

- To prevent the error about WinRM when trying to RDP into WKS1 from the Windows Admin Center -- go to command line and use the following command `winrm quickconfig` and RDP should be successful

