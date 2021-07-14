List of Windows Commands

### **Adding a New Admin User**
* net user "name" /add
* net localgroup administrators "name" /add

### **Check Hostname**
* hostname

### **Ping Another Network**
* ping -n 1 172.16.150.2 (By address)
* ping -n 1 champlain.edu (By host)

### **Checking Routing Path**
* traceroute "address"

### **DNS Query**
* nslookup champlain.edu

### **Web Request**
* curl 172.16.50.3