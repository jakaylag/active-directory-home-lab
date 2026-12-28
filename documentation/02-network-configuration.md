**Phase 2: Network Configuration**

**Objective**

Configure a private virtual network and assign a static IP address to DC01 in preparation for Active Directory Domain Services and DNS installation.

**Technologies Used**

- Oracle VirtualBox
- Windows Server 2025
- IPv4
- Command Prompt

**Network Configuration**

- Server Name: DC01
- Network Type: Internal Network
- Network Name: AD-Lab
- IP Address: 192.168.10.10
- Subnet Mask: 255.255.255.0
- Default Gateway: None
- Preferred DNS Server: 192.168.10.10
- DHCP: Disabled

**Implementation**

**Step 1: Virtual Network Configuration**

Configured the virtual network adapter to use an internal network, providing an isolated environment for communication between virtual machines.

**Step 2: Static IP Configuration**

Accessed the Ethernet adapter properties and manually configured the IPv4 address, subnet mask, and preferred DNS server.

A static IP address ensures that the intended domain controller maintains a consistent network address.

**Step 3: DNS Configuration**

Configured the preferred DNS server to use DC01's own IP address in preparation for DNS installation.

**Step 4: Network Verification**

Executed the `ipconfig /all` command in Command Prompt to verify the server name, static IP address, subnet mask, DNS settings, and DHCP status.

**Results**

Successfully configured and verified the static IPv4 settings for DC01, preparing the server for Active Directory Domain Services installation.

**Skills Demonstrated**

- Virtual network configuration
- IPv4 addressing
- Static IP configuration
- DNS configuration
- Command-line verification
- Windows Server administration
- Technical documentation
