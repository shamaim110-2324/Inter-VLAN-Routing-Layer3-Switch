# Inter-VLAN Routing using Layer 3 Switch | Cisco Packet Tracer

Configured Inter-VLAN Routing using Layer 3 Switch (SVI) - No Router Needed!

## What I Did:
- Created VLAN 10 and VLAN 20
- Configured Access Ports for PCs
- Configured Trunk Port between Switches
- Created SVI - Switched Virtual Interfaces
- Enabled IP Routing on Layer 3 Switch
- Tested with Ping - Successful!

## Commands:
vlan 10, vlan 20
interface vlan 10
ip address 192.168.10.1 255.255.255.0
interface vlan 20
ip address 192.168.20.1 255.255.255.0
ip routing
switchport mode trunk
no shutdown

## Author:
Shamaim Fatima | BZU Multan
