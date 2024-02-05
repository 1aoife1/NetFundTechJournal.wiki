In this lab, we analyzed network traffic and differences in ICMP/ARP packets based on their direction.

there were no new instructions that might be helpful, as this is based off the last labs groundwork.

ARP packets are packets that are broadcasted over a series of networks (or a just a local network) to ascertain/discover network connection information to then be able to send and receive information afterwards.

All you have to do to look through ARP packets is to just look for the ICMP protocol while filtering for your host or target ip address. or filter for 'arp'.