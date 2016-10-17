Packets are represented using a common data structure, `struct netpkt` aka `netpkt_t` (see [netpkt/pkt.h](https://github.com/byte-mug/net-carsten/blob/master/include/netpkt/pkt.h)). This is a small struct, containing all information required for representing the packet, metadata (such as IP-address or Mac-address) being excluded. The data that is contained within a packet, is represented by another structure, `struct netpkt_seg` aka `netpkt_seg_t` (see [netpkt/seg.h](https://github.com/byte-mug/net-carsten/blob/master/include/netpkt/seg.h)). The `netpkt_t` refers to its `netpkt_seg_t`-segments with the `->segs` field.

The `netpkt_seg_t` elements are organized as a singly linked list, so that a network packet can span multiple `netpkt_seg_t` elements arranged into a chain. The `netpkt_t` elements are organized as a singly linked list too, so that a batch of packets can be easily transmitted by holding only one pointer. Also, very efficient packet queues can be implemented this way.

### length, offset and _levels_

The `netpkt_seg_t` chain of a packet can have an arbitrary length, independent from the packet's length. The `netpkt_t` therefor defines fields to define offset and length of the packet-data within the segment chain.

A packet's length is represented through the field `->offset_length` which's value is `offset+length`. Thus it is possible to prepend or chop-off packet headers without recalculating the `->offset_length` field.

In order to retain pointers to multiple specific network layer headers, `netpkt_t` has multiple "_levels_" of offsets. The offsets for each level are stored in the field `->offsets[]` whereas the current level is stored in `->level`. The functions `netpkt_levelup()` and `netpkt_leveldown()` increase/decrease the level and copy the old offset to the new level.

Usually a `netXYZ_input()`-function will call `netpkt_levelup()` on a packet before chopping off the header and a `netXYZ_output()`-function will call `netpkt_leveldown()` before appending a header.

Whenever it is desired to switch between the _levels_ without overwriting their offset, the network stack will call `netpkt_switchlevel()` which increases or decreases the level.

```
<-------------------- Segments ----------------------->
+-----------------------------------------------------+
| Headroom... |Eth hdr|IP hdr|TCP hdr|   Payload ...  |
+-----------------------------------------------------+
^ 0           ^       ^      ^       ^ offsets[RAW]   ^ offset_length
              |       |      \ offsets[TCP]
              |       \ offsets[IP]
              \ offsets[Ethernet]

levels := [Ethernet, IP, TCP, RAW]
Figure 1. The concept of levels.
```

Note: _Levels_ are **not** firmly assigned to network layers.

### The netpkt_seg_t chain

As mentioned before, the packet data is represented as a chain of one or more `netpkt_seg_t` segments. As the network stack requires packet headers to be in an contigous area of memory. To archieve this, the function `netpkt_pullup()`is being called. In order to pull headers into one segment without requiring the allocation of new `netpkt_seg_t` objects, the segments have a *headroom* and a *tailroom*. Thus headers spanning two `netpkt_seg_t` buffers can be pulled up into the tailroom of the first one.

```
<--------------- Segment Buffer --------------->
+----------------------------------------------+
| Headroom...  | Segment Data... | Tailroom... |
+----------------------------------------------+
^ data         ^ data_ptr        ^ data_end    ^ datalimit

Figure 2. The concept of a netpkt_seg_t.
```

### Layer specific metadata.

Behind the fields describing the packet itself, the `netpkt_t` structure contains layer specific fields for the memoization of very special values. These fields are organized in a `union`, so that all of share them share the same memory. This means, that only one layer may store its specific data in a packet at a time.

There are currently two valid use cases for this:
* IPv6: storing the absolute offset to the last 'next_header' field.
* TCP: storing the sequence number of a segment

### Random facts and more informations.

* Almost always `netpkt_t` instances appear as "*pkt*" in the network stack.
* The `netpkt_t` struct has a field `->flags`
	* `NETPKT_FLAG_BROAD_L2` : On layer 2 the source address was a broadcast or multicast address.
	* `NETPKT_FLAG_BROAD_L3` : On (IPv4/IPv6) the source address was a broadcast or multicast address.
	* `NETPKT_FLAG_NO_UNICAST_L3` : The layer 3 must drop this packet, when the target address is an unicast address.
	* If present, the `NETPKT_FLAG_NO_UNICAST_L3` is set by the (wireless) network card driver to protect against the "hole-196" attack.
