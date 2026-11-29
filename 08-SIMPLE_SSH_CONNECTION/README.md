Secure Remote Management via SSHv2 on Cisco IOS

1. Objective
Configure and verify Secure Shell version 2 (SSHv2) remote access on a Cisco router and Layer 2 switch using local user authentication (login local), demonstrating the operational difference between standard user accounts (requiring enable secret escalation) and administrative accounts assigned privilege 15.

2. Network Topology & Hardware Inventory
   Devices Used
   1x Cisco 2911 Integrated Services Router (R1)
   1x Cisco Catalyst 2960-24TT Switch (SW1)
   1x End Device PC (Admin-PC)
   2x Copper Straight-Through Ethernet Cables

   Physical Cabling Connections
   Admin-PC (FastEthernet0) > SW1 (FastEthernet0/1)
   SW1 (GigabitEthernet0/1) > R1 (GigabitEthernet0/0)

3. IP Addressing Table

Device   | Interface           | IPv4 Address  | Subnet Mask | Default Gateway | Role / Access Level
R1         GigabitEthernet0/0    192.168.10.1    255.255.255.0  N/A,              Default Gateway & Standard SSH Target
SW1        VLAN 1 (SVI)          192.168.10.2    255.255.255.0  192.168.10.1      Management SVI & Privilege 15 SSH Target
Admin-PC   FastEthernet0         192.168.10.10   255.255.255.0  192.168.10.1      Administrative Workstation (SSH Client)

4. Step-by-Step Implementation Procedure
Phase 1: Workstation IP Configuration (Admin-PC)
  1. Open Admin-PC > Desktop > IP Configuration.
  2. Select Static and assign the following parameters:
     IPv4 Address: 192.168.10.10
     Subnet Mask: 255.255.255.0
     Default Gateway: 192.168.10.1
  3. Verification: Close the IP Configuration window and run ipconfig in the PC Command Prompt to confirm that 192.168.10.10 is active.
Phase 2: Router Configuration (R1 — Standard Local Authentication)
  1. Access the R1 CLI and enter Global Configuration Mode.
  2. Assign the hostname, domain name (required for RSA key generation), encrypted enable secret, and a standard local user account:
      enable
      configure terminal
      hostname R1
      ip domain-name lab.local
      enable secret CiscoEnable123!
      username paul secret Paul123!
   3. Generate a 1024-bit RSA key pair and enforce SSH version 2:
      crypto key generate rsa
      ip ssh version 2
   4. Restrict VTY lines 0 through 4 to accept SSH only and authenticate against the local user database:
      line vty 0 4
      login local
      transport input ssh
      exit
   5. Configure and activate the LAN gateway interface, then save the configuration:
      interface gigabitEthernet 0/0
      ip address 192.168.10.1 255.255.255.0
      no shutdown
      exit
   6. Verification: Execute show ip ssh in Privileged EXEC mode (R1#) to confirm that SSH Enabled - version 2.0 is active.

Phase 3: Switch Configuration (SW1 — Management SVI & Privilege 15 Access)
  1. Access the SW1 CLI and configure the hostname, domain name, enable secret, and a local user account with direct privilege 15 rights:
     enable
     configure terminal
     hostname SW1
     ip domain-name lab.local
     enable secret CiscoEnable123!
     username paul privilege 15 secret Paul123!
  2. Generate the 1024-bit RSA key pair and enable SSHv2:
     crypto key generate rsa
     Enter 1024 when prompted for modulus bits
     ip ssh version 2
  3. Configure the VLAN 1 Switched Virtual Interface (SVI) for remote IP management and set the default gateway:
     interface vlan 1
     ip address 192.168.10.2 255.255.255.0
     no shutdown
     exit
     ip default-gateway 192.168.10.1
  4. Secure all 16 VTY lines (0 to 15) using login local and SSH-only transport, then save the configuration:
     line vty 0 15
     login local
     transport input ssh
     exit
  5. Verification: Run show ip interface brief on SW1# to verify that Vlan1 shows IP 192.168.10.2 with Status up and Protocol up.     
      
