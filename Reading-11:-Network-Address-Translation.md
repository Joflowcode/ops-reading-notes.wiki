Reading

[Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)

I have read the definition of NAT and NAT Networks for weeks, and each time I thought I understood it, some reading or assignment took the concept furthur.

I am glad to say I finally got it! (Perhaps stil this is the tip of the ice berg, but this was still a definite aha noment for me.)

"Network Address Translation (NAT) is a process in which one or more local IP address is translated into one or more Global IP address and vice versa in order to provide Internet access to the local hosts"

What made it finally click though was the previous paragraph. I had learned that multiple devices can access the internet through one IP, I also had learned that NAT translates IPs to get hosts to the network.

But this was the first time both of those facts were listed together. The what and the how in one place. Aha for sure.

NAT does quite a bit too:

* Does the translation of port numbers 
* Masks the port number of the host with another port number, in the packet that will be routed to the destination.
* It makes the corresponding entries of IP address and port number in the NAT table. 

It also said my favorite word, that it **generally* ones on routers or firewalls. Interesting to learn what else. But as I've been learning in networking, just like the internet, there is also an exception, or rule to be negotiated for everything.

Relevant info for lab work:

> Generally, the border router is configured for NAT i.e the router which has one interface in the local (inside) network and one interface in the global (outside) network. When a packet traverse outside the local (inside) network, then NAT converts that local (private) IP address to a global (public) IP address. When a packet enters the local network, the global (public) IP address is converted to a local (private) IP address. 

Good to know the most appropriate way to set up NAT is on the border router.

Also NAT masks the source port number to avoid confusing which reply belongs to which host. It also logs an entry in the NAT table.


Lastly, "Inside refers to the addresses which must be translated. Outside refers to the addresses which are not in control of an organization. These are the network Addresses in which the translation of the addresses will be done."

Videos

[Network Address Translation (NAT)](https://www.professormesser.com/network-plus/n10-007/network-address-translation-3/)

[Common Network Types](https://www.professormesser.com/network-plus/n10-007/common-network-types/)

[IPv4 and IPv6 Addressing](https://www.professormesser.com/network-plus/n10-007/ipv4-and-ipv6-addressing/)