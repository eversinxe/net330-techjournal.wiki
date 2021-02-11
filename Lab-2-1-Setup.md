# Lab 2-1: Subnet Design

## Design Addressing
Complete the following table 

| VLAN | VLAN_NAME | HOSTS NEEDED | NETWORK | NETMASK | ROUTER ADDRESS |
| ---- | --------- | ------------ | ------- | ------- | -------------- |
| 1    | MANAGEMENT | 250         | 10.0.16.0 | 255.255.254.0 | 10.0.16.1 |
| 100  | FACSTAFF | 200 | 10.0.17.0 | 255.255.254.0 | 10.0.17.1 |
| 110 | STUDENT | 450 | 10.0.14.0 | 255.255.254.0 | 10.0.14.1 |
| 130 | STULAB1 | 35 | 10.0.18.0 | 255.255.255.192 | 10.0.18.1 |
| 140 | STULAB2 | 35 | 10.0.21.0 | 255.255.255.192 | 10.0.21.1 | 
| 200 | STUWIRELESS | 900 | 10.0.4.0 | 255.255.252.0 | 10.0.4.1 |
| 210 | FSWIRELESS | 650 | 10.0.8.0 | 255.255.252.0 | 10.0.8.1 |

## Start Builing Network in Packet Tracer
![image](https://user-images.githubusercontent.com/45649109/107673470-074dca00-6c64-11eb-93f2-0ef50f66c709.png)

## Edge Configuration
Configure Edge Switches
- Edge Switches
    - Add vlans to the vlan database
    - 100 and 110 to all
    - 130 (Lab1) in East-02 switch only
    - 140 (Lab2) in West-02 switch only
    - All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
    - All edge switches assigned VLAN 110 (Student) on ports 13-20
    - East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
    - West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24

### Useful commands:

    # (config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)

    # (config-if-range)switchport access vlan x (defines the vlan for all ports in the range)


### Configre End User Devices

- Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)
- Assign Student PC's IP's from VLAN 110
- Assign Lab PC's appropriate IP's


### Connect Devices to Edge Switch 

- Connect devices with copper to appropiate ports


**Verification that step 1 is complete **

- Ping devices on same vlan and same switch
- not able to ping different vlans or different switch


## Configure Trunking 

- Configure trunk ports for core switches
- Add vlans 100, 110, 130, and 140 to the vlan database on Core Switches
- Configure FastEthernet 0/1 and 0/2 as trunk ports for the appropriate vlans


### Configure trunk ports for edge switches
- Configure FastEthernet 0/1 as trunk port for the appropriate vlans


## Connect edge swtiches to core
- Create Cross-over cable connection between edge switch and core switch trunk ports

**Verification: You should now be able to ping between two systems on the same VLAN on different switches**


## Enable Routing 
- The Core Switches are multi-layer and can route
- We will use the EAST-Core Switch as the Router
- Enable routing on the the East-Core Switch
- Assign the router addresses from the table in step 1 to:
    - VLANs 100,110,130, 140 to East-Core

### Useful Commands: 

    # (config)ip routing (turns on routing on multilayer switches)
    #(config)interface vlan 100 (brings you into vlan interface config mode)
    # (config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)


**Verification: You should now be able to ping between two systems on different VLANs in EAST **


## Configure East-West Trunk
- Configure Gigabit Ethernet 0/1 on both East and West core switches as trunk ports for defined vlans
- Copper "cross-over" connector to connect those trunk ports

