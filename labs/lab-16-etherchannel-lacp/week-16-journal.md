# Week 16 - EtherChannel with LACP (2 Switches)

## Lab Summary

Built a 2-switch EtherChannel topology in EVE-NG using LACP (active/active) with 4 Ethernet links bundled into a single port-channel trunk. SW1 uses port-channel 10, SW2 uses port-channel 15 - different numbers to prove they are locally significant. All member ports configured as dot1q trunks before being added to the channel-group.

## What I Learned

- EtherChannel bundles multiple physical links into one logical link, giving both more bandwidth and redundancy without STP blocking
- LACP active/active is the most reliable negotiation mode - both sides send LACPDUs to verify the bundle
- Channel-group numbers are local to each switch - SW1 can use 10 and SW2 can use 15 and LACP still forms the bundle
- Port-channel is a logical interface - configure trunk/access settings on the port-channel interface, and member ports inherit or must match
- All member ports must match in speed, duplex, switchport mode, encapsulation, and VLAN settings or the bundle won't form
- Router IOL images in EVE-NG don't support port-channel - only L2 switch images have the channel-group command
- L3 switch IOL images (despite having routing features) also lack port-channel support in EVE-NG - EtherChannel is an L2 switch feature in IOL

## ENCOR Topics Covered

- EtherChannel configuration and verification
- LACP negotiation (active, passive, mode combinations)
- LACP vs PAgP vs static (mode on) comparison
- Port-channel as a trunk interface
- Load balancing across member links
- STP interaction with EtherChannel (single logical link)
- Member port consistency requirements

## Connection to Previous Labs

Labs 12-15 focused entirely on BGP path manipulation and policy (iBGP, communities, local preference, AS-PATH prepend, route aggregation). Lab 16 shifts to Layer 2 infrastructure with EtherChannel - a foundational technology that sits underneath the Layer 3 routing. In a real network, the BGP-speaking routers connect through switch fabrics that use EtherChannel for redundancy and bandwidth between switches.

## Next Steps

- Practice EIGRP named mode with unequal-cost load balancing (variance)
- Explore EtherChannel with VLANs and inter-VLAN routing
- Practice STP root bridge manipulation with EtherChannel
