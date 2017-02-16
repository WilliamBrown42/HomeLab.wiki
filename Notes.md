This page will be used for general notes as I go along. 

https://denlab.io/setup-a-wicked-grafana-dashboard-to-monitor-practically-anything/

Environments: PRD, TST, LAB, DEV  
Purpose: DC, WEB, etc. 
Number: ###
Special Case: denote in documentation 

(Environment)(Purpose)(Number)(Special Case)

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
* NIDS
* SIEM
* VPN – need to find and option here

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
* Email (Just for testing and internal)
    * Exchange – segment this
* Samba

OpenWRT - needs extra stuff for Hyper-V

### Dedicated Servers/Services  

**Domain Controller**  
    * AD DS
    * DNS
    * DHCP
**Windows Deployment (local DB or?)**
* SCCM? – how much should this be broken up/what is needed
* MDT dedicated – maybe, as backup? - also prereq
* WDS
* WSUS
* IIS 
* SQL ?
**Linux Deployment**
* Spacewalk ?
* Cobbler ?
* PostgreSQL

* Change Management? – git?  
* Monitoring – Analysis on what is needed 
* Nagios  
**Routing **  
* VyOS  
**Firewall**  
* pfsense  
**File Server**   
DFS ?
 
## Resource Tiers

### I/O - need to look at setting further
T1  
T2  
T3  
TS  

### Memory 
T1  512  
T2  1024  
T3  2048  
TS  

### Storage - look at this closer as well 
T1  64  
T2  128  
T3  256  
TS    

### Compute
T1  
T2  
T3  
TS  

https://github.com/skelterjohn/pipeline

Software:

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
http://www.shrubbery.net/tools.html  
https://www.proxmox.com/en/    
https://openvpn.net/  
https://theforeman.org/introduction.html  
https://www.graylog.org/
http://www.infoworld.com/article/2626259/data-center/server-virtualization-eight-great-virtual-appliances-for-vmware-free-for-the-downloading.html?page=2
https://selfhosted.libhunt.com/  
http://www.lansweeper.com/  
http://freeradius.org/  
https://developer.valvesoftware.com/wiki/Dedicated_Servers_List  
https://www.reddit.com/r/homelab/wiki/software  
https://github.com/SystemBro/SystemBroApp  
http://ipxe.org/  
https://www.sonicwall.com/  
https://www.sophos.com/en-us.aspx  
http://www.freenas.org/  
https://social.technet.microsoft.com/wiki/contents/articles/2969.windows-powershell-ise-add-on-tools.aspx


**Vaeem**  
https://www.veeam.com/pdf/guide/veeam_task_manager_1_0_for_hyper_en.pdf  
https://www.veeam.com/virtual-server-management-one-free.html  
https://www.veeam.com/linux-backup-free.html  
https://www.veeam.com/endpoint-backup-free.html  
https://www.veeam.com/data-center-availability-suite.html  
http://paulcunningham.me/powershell-collect-serverinfo-script/  
https://www.veeam.com/vm-backup-recovery-replication-software.html  

**Labs**  
https://www.cisco.com/c/en/us/solutions/enterprise/validated-design-program/networking_solutions_products_genericcontent0900aecd80601e22.html  
http://labs.ine.com/workbook/view/rs-v5-workbook/task/ines-ccie-r-s-v5-hardware-topology-MjU1NA%3D%3D  
https://www.gns3.com/marketplace/appliances
https://www.turnkeylinux.org/

Random Articles
https://social.technet.microsoft.com/wiki/contents/articles/2969.windows-powershell-ise-add-on-tools.aspx  
http://www.wooditwork.com/2010/08/16/exporting-all-that-useful-vm-information-with-powercli/  
https://msdn.microsoft.com/en-us/library/bb727114.aspx  
https://mnx.io/blog/a-proper-server-naming-scheme/
https://www.reddit.com/r/homelab/wiki/software/theforeman



