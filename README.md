# Domain-Build Summary and Overview
This project involved creating an environment with 5 Windows Servers, a Client, and supporting full fault tolerance among the roles. The domain name is named Clone.War as the theming of the project was Star Wars The Clone Wars. There are 60 total users, 12 Security Groups, Group Policy configuration, DHCP, DNS, file shares, and a web server. 

# Table of Contents
* Network Diagram
* Machine Information
* Aleen Configuration (settings, domain, users, and policies)
* Serolonis Configuration
* PolisMassa Configuration
* Trandosha Configuration
* Dathomir Configuration
* Wayland Configuration

# Network Diagram
Below is a diagram that I created of my environment

 <img width="9356" height="12241" alt="image" src="https://github.com/user-attachments/assets/452df4d9-85b8-427f-b13c-c53bef84a3db" />

# Machine Information
| Machine Name  | Roles | IP Address | Subnet | DNS Address
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| Aleen  | AD DS, DNS  | 192.168.35.1  | 255.255.255.0 | 192.168.35.1  |
| Serolonis  | AD DS, DHCP | 192.168.35.3  | 255.255.255.0  | 192.168.35.1 | 
| Trandosha  | DNS, FRSM (File Server Resource Manager)  | 192.168.35.5  | 255.255.255.0 | 192.168.35.1 | 
| Dathomir  | DHCP FRSM (File Server Resource Manager)  | 192.168.35.7  | 255.255.255.0 | 192.168.35.1 | 
| Wayland  | IIS  | 192.168.35.9  | 255.255.255.0  | 192.168.35.1 | 
| PolisMassa | Client  | DHCP  | 255.255.255.0  | 192.168.35.1 | 

Aleen is the Domain Controller, Serolonis is the DHCP server and the backup Domain Controller if Aleen goes down, Trandosha is a backup DNS but mainly FRSM server, Dathomir fills the role of backup DHCP and FRSM, and Wayland is the IIS server. PolisMassa is the client, but that's self explanatory.


# Aleen Configuration 
Aleen was the server with the most work as it was the Domain Controller. Below is a screenshot that shows the Server's name, IP, roles installed, and Domain name.
<img width="975" height="530" alt="image" src="https://github.com/user-attachments/assets/db88cba0-f4ba-41a5-8520-10bbe7c72d65" />

### Users, Groups, and the Organizational Units

dkdlk
