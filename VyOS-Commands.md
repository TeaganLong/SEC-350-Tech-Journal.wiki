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

### **Configuring for NAT**
* set nat source rule 10 description "NAT FROM DMZ to WAN"
* set nat source rule 10 outbound-interface eth0
* set nat source rule 10 source address 172.16.50.0/29
* set nat source rule 10 translation address masquerade
* commit 
* save

### **Configuring for DNS Forwarding**
* set service dns forwarding listen-address 172.16.50.2
* set service dns forwarding allow-from 172.16.50.0/29
* commit
* save

### **Shortcuts**
* clear console (clears the console window)
* ctrl + c (stops a ping)