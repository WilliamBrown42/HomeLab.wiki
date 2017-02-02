This page will be used for general notes as I go along. 

States Pg. 42  net/sysadmin:  
New  
Clean  
Configured  
Unknown  
Off  

Backups go in individual server
general policy on its own

### Document list of things to look over:  
* NIST  
* STIGS  
* CoBIT  
* PCI  
Add more.

## Services/Infrastructure/Roles/Things to think over

* WINS  
* Certificate Servers  
* PKI   
* Terminal Services  
* End point protection/AV  
    * IPS  
    * IDS  
* CRM  
* VoIP/SIP  
* DLP  
* SSH  
* Proxy  
* Load Balancing  
* SharePoint  
* TFTP  
* SFTP  
* SCCM components  
    * Virtual Machine Manager  
    * Mobile Device Manger  
    * Operation Manager  
    * Data Protection Manager  
    * Service Manager  
    * End Point Protection  
    * Configuration Manager  
    * App Controller  
    * Orchestrator  
* Junos for GNS lab / other platforms 
* FTP?
* Key mgmt?
* Remote Access
* RDS
* Telnet? (Only for specific uses.)
* Puppet/Foreman/etc?
* HID
* IPS
* NIPS
* Vmware
* XenServer
* NIDS
* SIEM
* VPN – need to find and option here
### Game Servers
* SteamCMD 
* Make section in the thing for both modded and vanilla?
* http://www.shrubbery.net/tools.html
* File Server?
    * OpenNAS?
    * Windows File Servers
* ERP 
* Web Servers
    * IIS
    * Apache
* Databases
    * Postgres
    * Microsoft SQL
    * MySQL
    * Oracle
* Domain Infrastructure
    * LDAP – OpenLDAP?
* Deployment/updates/lifecycle 
    * WDS
    * WSUS
    * Spacwalk?

## Operating Systems Supported? 
* Win 2k12 R2 DC
* Win 2k16 DC
* CentOS 

 
* Windows Client Base? 
    * Windows 10

## Software List
?
### Unsorted
* Remote Desktop
    * Guac
    * Chrome RDP
    * Windows RDP
* Switching
    * Hyper-V Vswitch – This seems like the likely option
    * Open vSwitch – need to do more research on this
* Network Monitoring
    * Solarwinds products ?
    * Cactus
    * Nagios
* GrayLog
* Other log mgmt?
* Syslog server?
* SNMP stuffs?
* Email (Just for testing and internal)
    * Exchange – segment this
* Samba

OpenWRT - needs extra stuff for Hyper-V

Backup?

# **BACKUPS**

### Dedicated Servers/Services  

**Hypervisor**  
* Hyper-V on Win2k12R2DC
**Domain Controller**  
    * AD DS
    * DNS
    * DHCP
**Windows Deployment (local DB or?)**
* SCCM? – how much should this be broken up/what is needed
* MDT dedicated – maybe, as backup?
* WDS
* WSUS
* IIS 
* SQL ?
**Linux Deployment**
* Spacewalk ?
* Cobbler ?
* PostgreSQL
* Ticket System – this will be moved to github as well as wiki
* IPAM
* Change Management? – git?  
* Monitoring – Analysis on what is needed / how many macines   
* Nagios  
**Routing **  
* VyOS  
**Firewall**  
* pfsense  
**File Server**   
DFS ?
 
## Resource Tiers

### I/O
T1   
T2  
T3  
TS  

### Memory 
T1  
T2  
T3  
TS  

### Storage 
T1  
T2  
T3  
TS  

### Compute
T1  
T2  
T3  
TS  

https://github.com/skelterjohn/pipeline

Server software:

https://github.com/DioJoestar/SteamCMD-GUI  
https://github.com/ShamelessCookie/condenser  
https://github.com/Shopify/dashing  
https://github.com/guptachetan1997/Episodes  
https://github.com/spacewalkproject/spacewalk  
http://www.alltubedownload.net/  
https://couchpota.to/  
https://wordpress.org/  
https://github.com/jcs/lobsters  
https://www.isc.org/downloads/bind/  




