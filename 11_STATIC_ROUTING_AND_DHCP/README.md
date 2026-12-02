Two-Router Static Routing and DHCP Documentation

1. Topology and Subnet Overview

   LAN Subnets:
     R1 LAN (SW1): 192.168.100.0/24 (255.255.255.0), R1 LAN gateway = 192.168.100.1
     R2 LAN (SW2): 192.168.200.0/24 (255.255.255.0), R2 LAN gateway = 192.168.200.1

   WAN Point-to-Point Link (/30 = 255.255.255.252):

     10.10.1.0/30: R1 WAN interface = 10.10.1.1 <-> R2 WAN interface = 10.10.1.2

2. Static Route Syntax and Core Rules

   ip route [Destination Network] [Subnet Mask] [Next-Hop IP]

   Destination Network + Subnet Mask: Configure only remote networks not already present as directly connected (C) or local (L)    entries in show ip route.

   Next-Hop IP: Use the IP address of the neighboring router interface directly connected to the local router—never the local      router's own IP address or a broadcast address.

   Return Path Requirement: Ensure both routers have routes to each other's remote LAN subnets so ping replies can return          across the network.

3. Router Static Route Configuration

   R1 (Route to R2 LAN)
   configure terminal
   ip route 192.168.200.0 255.255.255.0 10.10.1.2
   end
   copy running-config startup-config

   R2 (Route to R1 LAN)
   configure terminal
   ip route 192.168.100.0 255.255.255.0 10.10.1.1
   end
   copy running-config startup-config

4. DHCP and End-Device Verification

   DHCP Default Router: Include default-router in each router's DHCP pool (192.168.100.1 on R1 and 192.168.200.1 on R2) so      DHCP client PCs automatically receive a valid default gateway instead of 0.0.0.0.

  Verification Steps:

  Run show ip route on R1 and R2 to confirm C, L, and S entries.
  
  Run ipconfig on PCs in SW1 and SW2 to confirm DHCP IPv4 address, subnet mask, and default gateway.

  Run ping between PCs in 192.168.100.0/24 and 192.168.200.0/24 to verify Reply from ... with no Request timed out.

  

