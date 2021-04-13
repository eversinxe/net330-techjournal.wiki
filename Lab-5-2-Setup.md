# Lab 5-2 NAT Configuration - PAT

- Configure Router Interfaces

- Configure Routing

- Configure PAT on Router 1

  - Define "Inside" and "Outside" Interfaces

  - Create an address pool for the Public IP addresses that 192.168 clients can use. It only has one ip in the pool.


        R1(config)#ip nat pool 'test' 30.0.0.120 30.0.0.120 netmask 255.0.0.0


  - Create an access-list that defines which internal IP’s can use the Public IP pool test


        R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255


  - Assign pool and access rule to interface with nat statement


        R1(config)#ip nat inside source list 1 pool 'test' overload


- Simulation Mode

  - Simulation mode can be used to watch packets travel through your network to identify where points of failure are.]

  - Protocol filters can be used to filter out packets in simulation mode in order to focus on a specific protocol

    - Protocol filters can be set by navigating to simulation mode > edit filters (at the bottom) > choose what protocols you want to show/filter out