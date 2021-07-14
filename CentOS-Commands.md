List of CentOS Commands

### **Logging in as Root**
* sudo -i

### **Adding a new root user**
* adduser "name"
* passwd "name"
* usermod -aG wheel "name"

### **Setting hostname**
* hostnamectl set-hostname "name"

### **Setting Network Configs**
* nmtui edit ens192 (Brings you to nmtui screen where you can edit your network settings)

### **Viewing Network Settings**
* ifconfig or ifconfig/all

### **Checking status of services**
* systemctl status "service"
* Example: systemctl status httpd

### **Checking Firewall Settings**
* sudo firewall-cmd --list-all
* **Adding services:**
* sudo firewall-cmd --zone=public --permanent --add-service="service"
* sudo firewall-cmd --zone=public --permanent --list-services
* same commands for adding ports, just switch --add-service for --add-port

### **Restart Network**
* systemctl restart network