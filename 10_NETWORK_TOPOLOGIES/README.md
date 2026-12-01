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

PROJECT 3 STATIC ROUTING AND DHCP

1. Topology & Subnet Overview

   LAN Subnets:
       R1-Edge LAN (SW1): 192.168.10.0/24 (255.255.255.0), Router LAN IP - 192.168.10.1
       R3-Branch LAN (SW2): 192.168.20.0/24 (255.255.255.0), Router LAN IP = 192.168.20.1

   WAN Point-to-Point Links (/30 = 255.255.255.252, 2 usable host IPs: .1 at .2, .3 = broadcast):
       10.10.12.0/30: R2-Core (Gig0/1 = 10.10.12.1) ↔ R1-Edge (Gig0/0 = 10.10.12.2)
       10.10.13.0/30: R1-Edge (Gig0/2 = 10.10.13.1) ↔ R3-Branch (Gig0/0 = 10.10.13.2)
       10.10.23.0/30: R2-Core (Gig0/2 = 10.10.23.1) ↔ R3-Branch (Gig0/2 = 10.10.23.2)
   
2. Static Route Syntax & Core Rules

   ip route [Destination Network] [Subnet Mask] [Next-Hop IP]

   Destination Network + Subnet Mask: Add only remote networks missing from show ip route (C = directly connected, L = local /32 interface IP).
   Next-Hop IP: Always use the IP of the neighboring router interface directly linked to the router being configured—never the local router's own IP or the .3 broadcast address.
   Bidirectional Rule: Configure both outbound and return routes in both directions to avoid Request timed out.

3. Router Static Route Commands

   R1-Edge:
       configure terminal
       ip route 10.10.23.0 255.255.255.252 10.10.12.1
       ip route 192.168.20.0 255.255.255.0 10.10.13.2
       end
       copy running-config startup-config
   R2-Core:
       configure terminal
       ip route 192.168.10.0 255.255.255.0 10.10.12.2
       ip route 192.168.20.0 255.255.255.0 10.10.23.2
       ip route 10.10.13.0 255.255.255.252 10.10.12.2
       end
       copy running-config startup-config
   R3-Branch:
       configure terminal
       ip route 192.168.10.0 255.255.255.0 10.10.13.1
       ip route 10.10.12.0 255.255.255.252 10.10.23.1
       end
       copy running-config startup-config

4. End Devices, DHCP, and Verification Checklist

   PC Default Gateway: Verify that each PC has the exact router LAN gateway set (for example, 192.168.20.1 for 192.168.20.x PCs on SW2)—not 0.0.0.0.
   
   Verification Commands:
    show ip route — confirm C, L, and S entries.
    show cdp neighbor — confirm physical port connections (Gig0/0, Gig0/1, Gig0/2).
    ipconfig on PCs — confirm IPv4 address, Subnet Mask, and Default Gateway.
    ping across subnets — confirm Reply from ... with no Request timed out.
        
