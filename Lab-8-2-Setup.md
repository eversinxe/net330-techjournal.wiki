# Lab 8-2 BGP

  - Default route:


        ip route 0.0.0.0 0.0.0.0 <gateway>
        router ospf <id>
        default-information originate always


  - BGP


        router bgp <as-number>
        neighbor <peer-ip> remote-as <as-number>
        network <net-id> mask <subnet-mask>
        redistribute ospf 1 (if needed)


Can skip using network command if you use redistribute.