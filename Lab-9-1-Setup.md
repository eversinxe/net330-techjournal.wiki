# Lab 9-1 IPSEC

  - IPSEC configuration


        access-list <number> permit ip <src-network> <src-wildcard-mask> <dst-net> <dst-wildcard-mask>
        crypto isakmp policy <policy-no>
        > encryption aes 256
        > authentication pre-share
        > group 5
        crypto isakmp key <key> address <dst-address>
        crypto ipsec transform-set <set-name> esp-aes esp-sha-hmac
        crypto map <map-name> <policy-no> ipsec-isakmp
        > description "<description>"
        > set peer <dst-address>
        > set transform-set <set-name>
        > match address <number>
        interface <outbound interface>
        crypto map <map-name>

        # Verification
        crypto ipsec sa
        show crypto ipsec sa


Anything like `<number>` that is repeated in this codeblock means the actual value should be repeated. A line prefixed by > indicates that said line is executed inside of some configuration layer. Lines without the prefix are implied to therefore be entered into the configuration layer, except for the verification commands.


  - On Middlebury Router


        IP route 0.0.0.0 0.0.0.0 140.230.18.1


  - Do the same as Champlain Router but with different IP's

