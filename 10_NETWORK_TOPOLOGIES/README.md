PROJECT 1 STAR TOPOLOGY AND LAYER 2 VLAN SEGMENTATION

1. Objective
Configure a Star LAN topology on a Cisco Catalyst switch using static access ports to isolate traffic between two separate departments (VLAN 10 and VLAN 20) without inter-VLAN routing.
2. Topology & Addressing Table
Devices:
1x Cisco 2960-24TT Switch (SW-Star)
2x PCs (PC1-VLAN10, PC2-VLAN20)
2x Copper Straight-Through Cables

Device       | Interface     | VLAN             | IPv4 Address       | Subnet Mask
PC1-VLAN10     FastEthernet0   VLAN 10 (SALES)    192.168.10.10      255.255.255.0
PC2-VLAN20     FastEthernet0   VLAN 20 (IT)       192.168.20.10      255.255.255.0
SW-Star        Fa0/1           VLAN 10 (SALES)    N/A (Access Port)  N/A
SW-Star        Fa0/2           VLAN 20 (IT)       N/A (Access Port)  N/A

3. Switch Configuration (SW-Star)
    enable
    configure terminal
    hostname SW-Star
    
    vlan 10
    name SALES
    exit
    
    vlan 20
    name IT
    exit
    
    interface fastEthernet 0/1
    switchport mode access
    switchport access vlan 10
    exit
    
    interface fastEthernet 0/2
    switchport mode access
    switchport access vlan 20
    exit

4. Verification & Results

VLAN Assignment (show vlan brief): Confirmed VLAN 10 (SALES) active on Fa0/1 and VLAN 20 (IT) active on Fa0/2.
Layer 2 Isolation Test (ping 192.168.20.10 from PC1-VLAN10): Returned Request timed out (100% loss), verifying broadcast domain isolation between VLANs in the absence of a Layer 3 routing gateway.

PROJECT 2
