# Lab 4-1: Small Enterprise 

## I. Design

### 1. Plan your IP Address/Subnet scheme:

- You will use 10.X.0.0/8 where X is a random number

- Create a table for your IP subnets that includes

- Network Address, Subnet Mask, VLAN ID, Host Ranges, Default Gateway (Router) and DHCP pool ranges

- You need to include the following subnets:

- Default Subnet (VLAN 1) used for networking services such as DHCP and DNS (150 IP's)

- "Clinic" VLAN used for Dr.'s and Nurses (300 IP's)

- "Visitor" VLAN used by patients and guests (300 IP's)

- "Office" VLAN used for administrative staff (300 IP's)

- "Counseling" VLAN used by mental health practice (150 IPs)

Subnet Table should look like something below:

![image](https://user-images.githubusercontent.com/45649109/109038485-c7420a80-7699-11eb-8f07-6c79fde7074b.png)


### 2. Design the network in Packet Tracer:

- Create Border/Distribution, Core, and Edge boundaries

- NOTE: we will be using 1 Distribution are in this lab for simplicity - and the single Distribution - Switch/Router is also the Border Router

- Edge: North Wing switch, South Wing switch, and Counseling Center switch (South Wing):
    - use 2960's

- Core: North-Core, South-Core, and Data-Center-Core switches
    - use 2960's

- Add 2 servers to the core - one will be for DNS and one for DHCP

- Border/Distribution: Hospital Router 
    - Use 3560 Multilayer Switch

Workspace should look something like this:

![image](https://user-images.githubusercontent.com/45649109/109039080-636c1180-769a-11eb-95e6-962d533cd25c.png)



## II. Build

### 1. Configure Hospital Router

- Enable Routing

- Add VLANs to Router

- Add IP addresses to VLAN interfaces

in CLI type the following commands

    # ip routing 
    # enable 
    # int vlan 10 (number changes each time)
    # ip address 10.16.0.0 255.255.255.0 (IP and subnet changes each time)
    # no shutdown

- Configure trunk ports to connect to core switches


### 2. Configure North-Core Switch (can copy to South Later)

- Add VLANS

- Configure trunk ports to connect the Core Switch to router and Core Switch to edge switch


### 3. Configure North Wing Edge Switch (can copy to South later)

- Assign 6 ports to Clinic

- Assign 4 ports to Visitor

- Assign 6 ports to Office

- Configure trunk port to connect core switch


### 4. Configure Data-Center-Core switch

- Only uses VLAN 1 (so minimal config required)

- Connect Data-Center-Core to Router (Trunk not required on either side)


### 5. Configure DHCP Server 

- Assign DHCP server proper address

- Create DHCP pools for the client VLANs

    - ![image](https://user-images.githubusercontent.com/45649109/109220112-870c8600-7786-11eb-8717-d125bc27bae4.png)


- Remember to turn DHCP Service "On" in the PT services window

- Connect server to Data Center Core switch

- To get DHCP working - don't forget "Helper"

Type the following commands on the border server:

    # interface vlan 10 (changes each set up)
    # ip helper-address 10.16.0.2 (DOES NOT CHANGE)

### 6. Configure clients in North Wing Edge

- You should now have DHCP working so it should be easy

- Make sure connecting to the correct ports for the VLAN

- SCREENSHOT: North PC pinging South PC

    - ![image](https://user-images.githubusercontent.com/45649109/109223113-31d17400-7788-11eb-988f-9d8e595aa31b.png)


### 7. Configure DNS

- Assign appropriate IP address to the DNS server

- Connect to Data-Center-Core

- Enable DNS services

