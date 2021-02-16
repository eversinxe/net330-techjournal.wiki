# Lab 3-3 DHCP Server in Packet Tracer

### 1. Find and review your Subnet Table from Last Week's Lab
- We will use the same network set as we did in the previous week. 

### 2. Configure the DHCP Server
- Rename the generic server you enabled in the Lab Prep to DHCP-01
    - Click on the server and change the display name in Global settings
- Go to the services tab and enable DHCP
    - Click the ON button in services->DHCP
- Change the Start address of serverPool to 100 in the last octet
    - In the Start IP address section change the last octet from 0 to 100
    - serverPool is the Default Pool and cannot be removed. 
    - You will use this pool for VLAN 1 Management
- Create a Pool for each of the FacStaff, Student, Lab1 and Lab2 VLANs
    - Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)
    - Leave DNS at 0.0.0.0
    - Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)
    - Subnet Mask for that VLAN- get this correct!
    - Maximum Users - set this close to the requirements in your Subnet Table
    - TFTP leave at 0.0.0.0

### 3. Test the DHCP Server
- This will be a test to see if the DHCP is working properly
    - Add a workstation directly to East-Core-Switch on VLAN1 (use FA0/4 or other open interface)
    - Workstation should be able to get an IP address from the DHCP server (look at IP Configuration) 
         - ipconfig /renew

### 4. Configure DHCP Relay
- East-Core-Switch is the router for your VLANs. Remember - DHCP requests are broadcasts and cannot cross a router without help!
- To get DHCP broadcasts from your user VLANs (100, 110, 130, 140), you need to tell the router to forward them to your DHCP server.
- This is done with the "ip helper-address" vlan interface configuration
    - On East-Core-Switch, go into the interface configuration for FacStaff VLAN 100 (config t, interface vlan 100)
    - Use "ip helper-address" to provide the IP address of the DHCP server
Repeat steps for each user vlan

Within the CLI type the following commands:

    # interface vlan 100
    # ip helper-address 10.16.100.2
    # ip helper-address 10.16.2.1
    # ip helper-address 10.16.4.0
    # ip helper-address 10.16.12.0

### 5. Configure Clients to use DHCP
- Go into the configuration on your Admin, Student, and Lab Workstations, Laptops and change the Gateway from static to DHCP
- Your devices should get DHCP addresses
- All of your systems should be able to ping each other.