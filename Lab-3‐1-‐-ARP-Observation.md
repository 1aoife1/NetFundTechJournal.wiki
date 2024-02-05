In this lab, I used Wireshark to discover and interpret ARP packets on a local network.

some commands that I would find useful in the future is the linux command used to flush the arp cache “arp -d” and if that does not work "sudo ip -s -s neigh flush all"

Another instruction that I would find useful is the method to apply a packet filter on Wireshark. To do this you scroll down on the filter selection after typing in what you need to filter for. Eg. ip adress filtering = "ip_addr =="