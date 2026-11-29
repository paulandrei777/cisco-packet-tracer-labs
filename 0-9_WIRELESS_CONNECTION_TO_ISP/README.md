========================================================================
TWO WIRELESS HOUSES TO ISP - NAT OVERLOAD CONFIG & ROUTING SUMMARY
========================================================================
1. PROJECT EXPLANATION
- Cisco Packet Tracer networking lab connecting two wireless houses
  (House 1 on 192.168.10.0/24 and House 2 on 192.168.20.0/24, each with
  WRT300N wireless gateway, PC with WPC300N NIC, Laptop, and Smartphone)
  to a Cisco 2911 router with Loopback0 (8.8.8.8/32).
- Verifies Cisco 2911 'show running-config | include ip nat' showing
  'ip nat inside' on GigabitEthernet0/0 and GigabitEthernet0/1,
  'ip nat outside' on Loopback0, and PAT ('overload') bound to
  'GigabitEthernet0/0' using standard ACL 'HOUSES_NAC_ACL'.

2. ROUTING, WIRELESS & WAN ARCHITECTURE
- WAN & LAN Addressing: House 1 links via 10.10.2.0/30 (WRT300N
  10.10.2.2 -> 2911 Gi0/0 10.10.2.1) with LAN 192.168.10.1/24; House 2
  links via 10.10.3.0/30 (WRT300N 10.10.3.2 -> 2911 Gi0/1 10.10.3.1)
  with LAN 192.168.20.1/24; Loopback0 uses 8.8.8.8/32.
- Routing & NAT Behavior: Static routes ('S') on the Cisco 2911 direct
  traffic to 192.168.10.0/24 (via 10.10.2.2) and 192.168.20.0/24 (via
  10.10.3.2), while NAT/PAT translates eligible inside-to-outside
  traffic and WRT300N WAN-to-LAN NAT/firewall boundaries govern
  unsolicited inbound traffic.
- Key CLI & Verification Commands: 'show running-config | include ip nat',
  'show ip nat statistics', 'show access-lists', 'show ip route',
  'show ip interface brief', 'ping', and 'copy running-config
  startup-config'.
========================================================================
