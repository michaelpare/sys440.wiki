
VYOS01:

ETH0: WAN

Virtual VRRP IP: 10.0.17.76

IP: 10.0.17.106

Firewall:

   Default-drop

   Accept state established

   Accept 8/icmp

   accept 80/tcp

   accept 443/tcp

   accept VRRP from 10.0.5.56

NAT:

   inbound ETH0 destination port 22/tcp -> 10.0.6.7

   inbound ETH0 destination port 80/tcp -> 10.0.6.7

   Ip address masquerade


ETH1: LAN

Virtual VRRP IP: 10.0.5.1

IP: 10.0.5.2

Firewall:

   Default-drop

   Accept state established

   accept 80/tcp

   accept 443/tcp

   accept VRRP from 10.0.5.56
NAT:
   IP address masquerade

ETH2: OPT

Virtual VRRP IP: 10.0.6.1

IP: 10.0.6.2

Firewall:

   Default-drop

   Accept state established

   accept 80/tcp

   accept 443/tcp

   accept VRRP
NAT:
   IP address masquerade


VYOS02:

ETH0: WAN

Virtual VRRP IP: 10.0.17.76

IP: 10.0.17.56

Firewall:

   Default-drop

   Accept state established

   Accept 8/icmp

   accept 80/tcp

   accept 443/tcp

   accept VRRP from 10.0.5.56

NAT:

   inbound ETH0 destination port 22/tcp -> 10.0.6.7

   inbound ETH0 destination port 80/tcp -> 10.0.6.7

   Ip address masquerade


ETH1: LAN

Virtual VRRP IP: 10.0.5.1

IP: 10.0.5.3

Firewall:

   Default-drop

   Accept state established

   accept 80/tcp

   accept 443/tcp

   accept VRRP from 10.0.5.56

NAT:
   IP address masquerade

ETH2: OPT

Virtual VRRP IP: 10.0.6.1

IP: 10.0.6.3

Firewall:

   Default-drop

   Accept state established

   accept 80/tcp

   accept 443/tcp

   accept VRRP
NAT:
   IP address masquerade
