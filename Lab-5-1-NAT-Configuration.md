Class Activity 1 - Configuring Static NAT

Configuring of static NAT is straight forward. In this example, we have a web server connected to Router 1. Our web server is using the Private IP address of 10.0.0.2.

Our goal is to "masquerade" the source IP so we want to use  a static "mapping" of 50.0.0.1 as the public IP address for this server.

Our task is to configure NAT on Router 1 to translate  to the web server's local IP of 10.0.0.2  to a public address of  50.0.0.1.

Network Diagram: We want 10.0.0.2 to be accessible as 50.0.0.1 from 30.0.0.2 

- [[Lab 5-1 Setup]]