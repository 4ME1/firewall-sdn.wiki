cisco1#conf t
cisco1(config)#vlan 2
cisco1(config-vlan)#name vlan_H1
cisco1(config-vlan)#exit
cisco1(config)#interface fastEthernet 0/1
cisco1(config-if)#switchport mode access
cisco1(config-if)#switchport access vlan 2
cisco1(config-if)#ex
cisco1(config)#interface fastEthernet 0/11
cisco1(config-if)#switchport mode access
cisco1(config-if)#switchport access vlan 2 
cisco1(config-if)#ex
