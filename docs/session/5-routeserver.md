---
description: "Implement a BGP route server that distributes prefixes between ISPs at an Internet Exchange Point without changing the AS path or the BGP next hops."
---
# BGP Route Server in an Internet Exchange Point

Internet Exchange Points (IXPs) provide a layer-2 network shared between participating Internet Service Providers (ISPs). While IP forwarding and BGP peering remain under the control of the ISPs, many IXPs offer a *route server* functionality -- participants can peer with a shared BGP daemon that distributes the participants' BGP prefixes *without modifying the AS path or BGP next hops*.

![Lab topology](topology-routeserver.png)

In this lab exercise, you'll implement a BGP route server on a small Internet Exchange Point.
    
## Existing BGP Configuration

The routers in your lab use the following BGP AS numbers. Each ISP router advertises an IPv4 prefix.

| Node/ASN | Router ID | Advertised prefixes |
|----------|----------:|--------------------:|
| **AS65000** ||
| rs | 10.0.0.1 |  |
| **AS65100** ||
| isp1 | 192.168.100.1 | 192.168.100.0/24 |
| **AS65103** ||
| isp2 | 192.168.103.1 | 192.168.103.0/24 |
| **AS65107** ||
| isp3 | 192.168.107.1 | 192.168.107.0/24 |

The routers have these EBGP sessions. _netlab_ configures them automatically; if you're using another lab infrastructure, you'll have to configure your devices manually.

| Node | Router ID /<br />Neighbor | Router AS/<br />Neighbor AS | Neighbor IPv4 |
|------|---------------------------|----------------------------:|--------------:|
| **isp1** | 192.168.100.1 | 65100 |
| | rs | 65000 | 172.16.42.1 |
| **isp2** | 192.168.103.1 | 65103 |
| | rs | 65000 | 172.16.42.1 |
| **isp3** | 192.168.107.1 | 65107 |
| | rs | 65000 | 172.16.42.1 |
| **rs** | 10.0.0.1 | 65000 |
| | isp1 | 65100 | 172.16.42.2 |
| | isp2 | 65103 | 172.16.42.3 |
| | isp3 | 65107 | 172.16.42.4 |

## Device Requirements {#req}

* Use any device [supported by the _netlab_ BGP configuration module](https://netlab.tools/platforms/#platform-routing-support) for ISP1 and RS routers.
* ISP2 and ISP3 have to be configured as [route server clients](https://netlab.tools/plugins/bgp.session/#platform-support). _netlab_ can configure that nerd knob on many supported devices, but if you want to use another device, you'll have to configure it yourself.
* You can do automated lab validation with Arista EOS or FRRouting running on ISP2 and ISP3.

## Start the Lab

You can start the lab [on your own lab infrastructure](../1-setup.md) or in [GitHub Codespaces](https://github.com/codespaces/new/bgplab/bgplab) ([more details](https://bgplabs.net/4-codespaces/)):

* Change directory to `session/5-routeserver`
* (Optional) enable the [extra tools you want to use](../5-tools.md)
* Execute `netlab up`.
* Log into your devices with `netlab connect` and verify their IP addresses and EBGP sessions.

!!! tip
    If the device you want to work with does not support the BGP Route Server functionality, use FRRouting as the route server. Start the lab with `netlab up -s nodes.rs.device=frr` and (if you're not familiar with FRRouting configuration) configure the route server with `netlab config route_server -l rs`.

## The Problem

Log into ISP1 and check its BGP table. The routes from AS 65103 and 65107 are in the BGP table, but while the next hops point to ISP2 and ISP3, the AS path contains AS 65000 (IXP AS number):

```
$ netlab connect isp1 --show ip bgp
Connecting to clab-rs-isp1 using SSH port 22, executing show ip bgp
BGP routing table information for VRF default
Router identifier 10.0.1.1, local AS number 65100
Route status codes: s - suppressed contributor, * - valid, > - active, E - ECMP head, e - ECMP
                    S - Stale, c - Contributing to ECMP, b - backup, L - labeled-unicast
                    % - Pending best path selection
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI Origin Validation codes: V - valid, I - invalid, U - unknown
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  AIGP       LocPref Weight  Path
 * >      192.168.100.0/24       -                     -       -          -       0       i
 * >      192.168.103.0/24       172.16.42.3           0       -          100     0       65000 65103 i
 * >      192.168.107.0/24       172.16.42.4           0       -          100     0       65000 65107 i 
```

We would like to hide the fact that the routes (but not traffic) pass through AS 65000, and a BGP route server (defined in [RFC 7947](https://datatracker.ietf.org/doc/html/rfc7947)) is exactly what we need.

## Configuration Tasks

Configuring BGP route server clients is easy (assuming your device supports the BGP route server functionality) and usually takes a single command similar to **neighbor route-server-client** configured either in the BGP routing process or within an address family:

* On RS, configure ISP1, ISP2, and ISP3 as route server clients. 

After configuring the route server clients, the route server sends EBGP updates without its AS number in the AS path. Most BGP implementations reject such updates as the first AS number in the AS path should be the neighbor's AS number. You have to turn off that check with a command similar to **no neighbor enforce-first-as**:

* On ISP1, turn off the *first AS* check on the EBGP session with RS (it's already turned off on ISP2 and ISP3).

!!! Warning
    After configuring RS and ISP1, you might have to resend the EBGP updates from RS. Use a command similar to `clear ip bgp * soft` or `clear ip bgp *`.
    
## Verification

You can use the **netlab validate** command if you use Arista EOS or FRRouting on ISP2 and ISP3. The validation tests check:

* The state of the EBGP session between RS and ISP1/ISP2.
* Whether RS propagates routing updates from ISP1 to ISP2/ISP3.
* Whether the EBGP updates from RS contain the unmodified AS path.
* Whether ISP1 accepts EBGP updates from RS (we have to use a **ping** command to check that).

For example, this is the result you'd get if you ran the validation test before performing the configuration tasks:

![](session-routeserver-validate.png)

If the **netlab validate** command fails or you're using another network operating system on the ISP routers, check the state of the BGP table on ISP1. It should contain prefixes advertised by ISP2/ISP3 without AS 65000 in the AS path:

```
$ netlab connect isp1 --show ip bgp
Connecting to clab-rs-isp1 using SSH port 22, executing show ip bgp
BGP routing table information for VRF default
Router identifier 10.0.1.1, local AS number 65100
Route status codes: s - suppressed contributor, * - valid, > - active, E - ECMP head, e - ECMP
                    S - Stale, c - Contributing to ECMP, b - backup, L - labeled-unicast
                    % - Pending best path selection
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI Origin Validation codes: V - valid, I - invalid, U - unknown
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  AIGP       LocPref Weight  Path
 * >      192.168.100.0/24       -                     -       -          -       0       i
 * >      192.168.103.0/24       172.16.42.3           0       -          100     0       65103 i
 * >      192.168.107.0/24       172.16.42.4           0       -          100     0       65107 i
```

**Next:**

* [Dynamic BGP Peers](9-dynamic.md)
* [Passive BGP Sessions](8-passive.md)

## Further Reading {#further}

You might find these blog posts useful:

* [Why Do Internet Exchanges Need Layer-2?](https://blog.ipspace.net/2012/07/why-do-internet-exchanges-need-layer-2/) explains why most Internet Exchange Points use a shared layer-2 network.
* [A fresh look at BGP's NEXT_HOP](https://www.noction.com/blog/bgp-next-hop) explains how BGP routers set the BGP next hop and why a route server does not change it.
* [The BGP Multi Exit Discriminator](https://www.noction.com/knowledge-base/bgp-multi-exit-discriminator) (also mentioned in the [MED](../policy/6-med.md#further) lab exercise) describes how route servers are used at Internet Exchange Points and how they handle the MED attribute.

## Reference Information

### Lab Wiring

| Origin Device | Origin Port | Link Name (NET) | Description          |
|---------------|-------------|-----------------|----------------------|
| isp1 | Ethernet1 | rs_1 | IXP LAN |
| isp2 | eth1 | rs_1 | IXP LAN |
| isp3 | eth1 | rs_1 | IXP LAN |
| rs | Ethernet1 | rs_1 | IXP LAN |

### Lab Addressing

| Node/Interface | IPv4 Address | IPv6 Address | Description |
|----------------|-------------:|-------------:|-------------|
| **isp1** |  192.168.100.1/24 |  | Loopback |
| Ethernet1 | 172.16.42.2/24 |  | IXP LAN |
| **isp2** |  192.168.103.1/24 |  | Loopback |
| eth1 | 172.16.42.3/24 |  | IXP LAN |
| **isp3** |  192.168.107.1/24 |  | Loopback |
| eth1 | 172.16.42.4/24 |  | IXP LAN |
| **rs** |  10.0.0.1/32 |  | Loopback |
| Ethernet1 | 172.16.42.1/24 |  | IXP LAN |
