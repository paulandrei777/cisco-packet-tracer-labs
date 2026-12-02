# 3-Router Static Routing with Router-on-a-Stick and DHCP

Overview
This project implements inter-VLAN routing, dynamic IP allocation via DHCP, and full end-to-end connectivity across three routers (R1_A, R2_B, R3_C) and three switches (SW1, SW2, SW3) using static routes in Cisco Packet Tracer.

IP Addressing Table

LAN Subnets (Router-on-a-Stick Subinterfaces)

Router | 	Switch |	VLAN     | 	Network ID    |	  Subnet Mask   |	Default Gateway (.1)
R1_A	    SW1	      VLAN 10	    192.168.10.0	    255.255.255.0	  192.168.10.1
R1_A	    SW1	      VLAN 20	    192.168.20.0	    255.255.255.0	  192.168.20.1
R1_A	    SW1      	VLAN 30	    192.168.30.0	    255.255.255.0	  192.168.30.1
R2_B	    SW2	      VLAN 10    	192.168.110.0	    255.255.255.0	  192.168.110.1
R2_B	    SW2	      VLAN 20    	192.168.120.0	    255.255.255.0  	192.168.120.1
R2_B	    SW2	      VLAN 30    	192.168.130.0    	255.255.255.0  	192.168.130.1
R3_C	    SW3	      VLAN 10	    192.168.210.0    	255.255.255.0	  192.168.210.1
R3_C	    SW3	      VLAN 20    	192.168.220.0    	255.255.255.0	  192.168.220.1
R3_C	    SW3	      VLAN 30    	192.168.230.0    	255.255.255.0  	192.168.230.1

Router,Switch,VLAN,Network ID,Subnet Mask,Default Gateway (.1)
R1_A,SW1,VLAN 10,192.168.10.0,255.255.255.0,192.168.10.1
R1_A,SW1,VLAN 20,192.168.20.0,255.255.255.0,192.168.20.1
R1_A,SW1,VLAN 30,192.168.30.0,255.255.255.0,192.168.30.1
R2_B,SW2,VLAN 10,192.168.110.0,255.255.255.0,192.168.110.1
R2_B,SW2,VLAN 20,192.168.120.0,255.255.255.0,192.168.120.1
R2_B,SW2,VLAN 30,192.168.130.0,255.255.255.0,192.168.130.1
R3_C,SW3,VLAN 10,192.168.210.0,255.255.255.0,192.168.210.1
R3_C,SW3,VLAN 20,192.168.220.0,255.255.255.0,192.168.220.1
R3_C,SW3,VLAN 30,192.168.230.0,255.255.255.0,192.168.230.1
WAN Point-to-Point Links (/30)

Link         |	Network ID |	Subnet Mask       |	Notes / Known IPs
R1_A - R2_B	    10.10.12.0	  255.255.255.252	    .1 / .2 across link
R1_A - R3_C	    10.10.13.0	  255.255.255.252	    .1 / .2 across link
R2_B - R3_C	    10.10.23.0	  255.255.255.252	    R3_C Gig0/2: 10.10.23.2

Configuration Steps

1. Switch VLANs and Trunks (SW1, SW2, SW3): Created VLANs 10, 20, and 30, assigned access ports to their corresponding VLANs, and configured trunk ports toward the routers.
2. Router-on-a-Stick Subinterfaces: Created .10, .20, and .30 subinterfaces on each router's LAN interface using encapsulation dot1Q and assigned .1 IP addresses.
3. WAN Interfaces: Configured /30 IP addresses on router-to-router links and verified operational status and CDP neighbors.
4. DHCP Pools: Configured excluded addresses and DHCP pools for VLAN subnets so client hosts automatically receive IP addresses and default gateways.
5. Static Routing: Configured six static routes per router (ip route  255.255.255.0 ) targeting the remote VLAN networks of the other two routers through the next-hop interface IP.

Verification
1. Checked interface status with show ip interface brief and switch trunks with show interfaces trunk.
2. Verified static routes (S) in show ip route.
3. Tested end-to-end reachability with ping across client PCs in different VLANs and routers.
4. Saved running configurations using write memory or copy running-config startup-config.

