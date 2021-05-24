### **Setting the Hostname**
* configure
* set system host-name "hostname"
* commit
* save
* exit

### **Checking Interfaces**
* show interfaces

### **Editing Interfaces**
* delete interfaces ethernet eth0 address dhcp
* set interfaces ethernet eth0 address 10.0.17.150/24
* commit
* save

### **Setting Interface Description**
* configure
* set interfaces ethernet eth0 description SEC350-WAN
* commit
* save
* exit

### **Setting DNS and Default Gateway**
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* set system name
* set system name-server 10.0.17.2
* commit 
* save
* exit

### **Shortcuts**
* clear console (clears the console window)
* ctrl + c (stops a ping)