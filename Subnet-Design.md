## Commands to navigate different modes on a Cisco Switch/Router

### enable          
     enters you into privileged EXEC mode from user EXEC Mode                          
     Router# = privileged EXEC mode  

### configure terminal or config t
     enter you into global configuration mode from the privileged EXEC mode
     Router(config)# = global configuration mode

### interface <interface name+number> or int <interface name+number>
     enters you into interface configuration from global configuration mode
     Router(config-if)# = interface configuration

### exit
     will return you to the last mode you where in

### end
     will take you to privileged EXEC mode

## Vlans

### Create Vlans
#### vlan <number>
     creates a vlan when in global configuration mode
#### name <vlan name>
     adds a name to the vlan when in vlan configuration

### Add interface to vlan
#### switchport mode access
     from interface configuration mode change that interfaces mode to access
#### switchport access vlan <number>
     add that interface to the vlan in access mode
#### switchport mode trunk
     from interface configuration mode change that interfaces mode to trunk
#### switchport trunk native vlan <number>
     add that interface to the vlan in trunk mode
#### interface range <interface name + number-number>
     from global configuration mode go into interface configuration for the range on interfaces entered