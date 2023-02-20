# Ransomware and Mitigation
> Goal of the lab is create your own malware and armed with that knowledge, defend the target from it using whatever tools you come up with in your research.  

# Ransomware

# Mitigation

## Detection: Tiger
> Open source software that performs security audits and intrusion detection. It then gives an output in a txt file that goes over what was found and the prevention steps. It uses POSIX tools in the backend to run this.  
  
Update first  
`sudo apt-get update -y`  

Install Tiger
`sudo apt-get install -y tiger`  

To run software enter the following command  
`sudo tiger`  

Output should look like this:  

Output file /var/jkdl;jaf/ should look similar to this:



[source](https://www.makeuseof.com/best-tools-to-scan-linux-server-malware-and-security-flaws/)

## Backup: grsync
> This is a backup and file synchronization tool for Linux that has a GUI to use for ease of access    
  
Update first  
`sudo apt-get update -y`  

Install grsync  
`sudo apt-get install -y grsync`

Once downloaded it should look like this:  
![image](https://user-images.githubusercontent.com/56058382/220169204-37f65200-49ad-47b3-8c71-96e8b551d512.png)  

[source](https://zoomadmin.com/HowToInstall/UbuntuPackage/grsync)

