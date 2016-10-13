The `netif_t` structure generally represents a network device (real device, virtual device, etc.).
It holds a pointer to a struct containing device-driver-specific function-pointers. It also contains a pointer for to private data of the device-driver.

Aside the device-specific data, `netif_t` also contains data specific to several protocols like TCP, IP, ICMP, ARP and Neighbor Discovery.

### Sending and receiving packets

A `netif_t` instance is used to specify a target network interface to send out network packets:

```c
/* The network device object.  */
netif_t *nif = ...;

/* The packet. */
netpkt_t *pkt = ...;

/* More stuff we need in this example. */
net_sockaddr_t src_addr;
net_sockaddr_t dst_addr;
uint8_t protocol;
uint8_t tos;
uint8_t ttl;
char dont_fragment;
char dont_route;

/* ... initializing these varables ... */

/* Now we send an IPv4 packet. */
netipv4_output(nif,pkt,&src_addr,&dst_addr,protocol,tos,ttl,dont_fragment,dont_route);
```

If a packet is received, the network driver will call a function like `netipv4_input()`, depending on the layer 3 protocol.

### Random Facts
* Almost always `netif_t` instances appear as "nif" or "netif" in the network stack.
	* "nif" is preferred for new code.
	* "netif" is mostly used by code copied from FNET, from which net-carsten is derived.
* The `->device_mac` field holds the 6-byte (48-bit) MAC-address of the device (still used by ARP)
* the `->device_addr` holds a more flexible representation of the hardware-address used by the IPv6 *neighbor discovery protocol*.