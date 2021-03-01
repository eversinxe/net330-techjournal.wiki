# Lab 5-1 NAT Configuration - Static NAT


### Configure interfaces on Router 1 (R1):

    Router>enable
    Router#configure terminal
    Router(config)#hostname R1
    R1(config)#interface fastethernet 0/0
    R1(config-if)#ip address 10.0.0.1 255.0.0.0
    R1(config-if)#no shutdown
    R1(config-if)#exit
    R1(config)#interface serial 0/0/0
    R1(config-if)#ip address 20.0.0.2 255.0.0.0
    R1(config-if)#no shutdown
    R1(config-if)#exit


### Configure Interfaces on Router 0 (R0)

    Router>enable
    Router#configure terminal
    Router(config)#hostname R0
    R0(config)#interface fastethernet 0/0
    R0(config-if)#ip address 30.0.0.1 255.0.0.0
    R0(config-if)#no shutdown
    R0(config-if)#exit
    R0(config)#interface serial 0/0/0
    R0(config-if)#ip address 20.0.0.1 255.0.0.0
    R0(config-if)#clock rate 64000
    R0(config-if)#bandwidth 64
    R0(config-if)#no shutdown
    R0(config-if)#exit


### Configure Routing:

On Router 1:

    R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1

On Router 0:

    R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2


From the PC's, test connectivity by pinging the router address of 20.0.0.1 and 30.0.0.1

 As you have seen in the configuration, there is no direct route to 10.0.0.2 from the  30.0.0.0/8 network. So the PCs cannot reach it - test with ping and it should fail.


### Configure Static NAT on Router 1

Define "Inside" and "Outside" on your NAT interfaces:

    R1(config)#interface fastEthernet 0/0
    R1(config-if)#ip nat inside
    R1(config-if)#exit
    R1(config)#interface serial 0/0/0
    R1(config-if)#ip nat outside
    R1(config-if)#exit


### Create the Static Rule:

    R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1


You should now be able to ping the web server using it's NAT address of 50.0.0.1

Open up the web page of 50.0.0.1 on one of the PC's