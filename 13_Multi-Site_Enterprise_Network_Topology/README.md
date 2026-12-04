Multi-Site Enterprise Network Topology: VLAN Segmentation, Router-on-a-Stick, DHCP, Port Security & OSPFv2


Overview
This lab demonstrates the design, configuration, and verification of a segmented two-site enterprise network in Cisco Packet Tracer. The architecture isolates departmental traffic at Layer 2 using VLANs and 802.1Q trunking, enforces access-layer security with Switch Port Security, provides automated IP addressing via Router-based DHCP pools, enables local inter-VLAN routing using Router-on-a-Stick (ROAS), and achieves dynamic end-to-end Layer 3 reachability across sites using Single-Area OSPFv2 (Area 0).

Core Technologies & Features Implemented
  VLAN Segmentation & 802.1Q Trunking: Departmental isolation across dedicated subnets (VLAN 10, VLAN 20 on Site 2 / SW2; VLAN 30, VLAN 40 on Site 1 / SW1) carried over IEEE 802.1Q trunk links.

  Router-on-a-Stick (ROAS): Single physical GigabitEthernet interfaces divided into dot1Q subinterfaces (G0/1.10, G0/1.20, G0/1.30, G0/1.40) acting as default gateways for their respective VLANs.

  Dynamic Host Configuration Protocol (DHCP): Centralized router DHCP pools configured with excluded gateway/static IP ranges, network masks, and default gateways.

  Switch Port Security: Access ports locked to end-host MAC addresses to prevent unauthorized device connections.

  Dynamic Routing with OSPFv2 (Area 0): Single-area OSPF exchanging connected LAN subnets and the point-to-point /30 WAN link (10.10.12.0/30) between R1 and R2.

  Layer 2 Inter-Switch Link Behavior: Dedicated switch-to-switch trunk connection supporting same-VLAN Layer 2 forwarding and Spanning Tree Protocol (STP) topology awareness, while cross-subnet traffic is routed at Layer 3.

IP Addressing & VLAN Allocation Table

Site / Router     | Switch | VLAN ID | Department / Role     | Subnet (CIDR)  | Default Gateway   | OSPF Wildcard Mask
WAN Link (R1 ↔ R2)	 —	       —	     Point-to-Point Transit	10.10.12.0/30	    10.10.12.1 (R1)	    0.0.0.3
                                                                                 / 10.10.12.2 (R2)  0.0.0.3
Site 2 (R2)	         SW2	    VLAN 10	 IT 10 (10_IT)            192.168.10.0/24	 192.168.10.1	      0.0.0.255
Site 2 (R2)        	 SW2	    VLAN 20	 ACCOUNITNG 20 (20_ACCT)  192.168.20.0/24	 192.168.20.1	      0.0.0.255
Site 1 (R1)	         SW1	    VLAN 30	 HR (30_HR)	              192.168.30.0/24	 192.168.30.1   	  0.0.0.255
Site 1 (R1)	         SW1	    VLAN 40	 Registrar (40_REGISTRAR)	192.168.40.0/24	 192.168.40.1   	  0.0.0.255


Configuration Summary

1. Switch Layer 2 Configuration (SW1 & SW2)
   Created local departmental VLANs (vlan 10, vlan 20 on SW2; vlan 30, vlan 40 on SW1).
   
   Assigned host interfaces to access mode (switchport mode access, switchport access vlan ) and enabled Port Security (switchport port-security, switchport port-security mac-address sticky).
   
   Configured uplink ports to routers and the inter-switch link as 802.1Q Trunks (switchport mode trunk).

2. Router-on-a-Stick & DHCP (R1 & R2)
   Enabled physical LAN interfaces (no shutdown) and created dot1Q subinterfaces matching each VLAN ID (encapsulation dot1Q ).

   Excluded static/gateway addresses (ip dhcp excluded-address) and configured DHCP pools (network, default-router) for automatic host IP assignment.

3. Single-Area OSPFv2 Routing (R1 & R2)

   Configured OSPF Process 1 in Area 0 using Network IDs and Wildcard Masks:

   R1 OSPF Configuration:
    router ospf 1
    network 10.10.12.0 0.0.0.3 area 0
    network 192.168.30.0 0.0.0.255 area 0
    network 192.168.40.0 0.0.0.255 area 0
   
   R2 OSPF Configuration:
    router ospf 1
    network 10.10.12.0 0.0.0.3 area 0
    network 192.168.10.0 0.0.0.255 area 0
    network 192.168.20.0 0.0.0.255 area 0

Verification & Testing

OSPF Neighbor Adjacency (show ip ospf neighbor): Verified FULL/DR and FULL/BDR states across 10.10.12.0/30 (GigabitEthernet0/0).

Dynamic Routing Table (show ip route): Confirmed O (OSPF) routes populated on both R1 (192.168.10.0/24, 192.168.20.0/24) and R2 (192.168.30.0/24, 192.168.40.0/24).

Trunk & MAC Table Audits (show interfaces trunk, show mac address-table): Verified STATIC port-security MAC entries on access ports and DYNAMIC entries across trunk links.

End-to-End Connectivity (ping): Confirmed bidirectional ICMP reachability between hosts across all four departmental VLANs (VLAN 10, VLAN 20, VLAN 30, and VLAN 40).

Configuration Persistence: Saved active configurations to NVRAM (write memory / copy running-config startup-config) on all routers and switches.



