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