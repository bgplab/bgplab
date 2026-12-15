---
description: "Connect two sites through an MPLS/VPN provider with two-way redistribution between OSPF and BGP on the WAN edge routers."
---
# Redistribute IGP Information into BGP

When using BGP to connect to the public Internet, you should advertise the minimum number of prefixes needed to make your site reachable from the Internet -- the best approach is to configure the prefixes you want to advertise as you did in the [Advertise IPv4 Prefixes to BGP Neighbors](3-originate.md) lab exercise. That makes little sense when using BGP as a generic routing protocol, for example, when connecting your sites to an MPLS/VPN service. In these scenarios, it's better to redistribute local routing information (connected subnets, static routes, and IGP routes) into the BGP table; you'll practice the route redistribution approach in this exercise.

Your lab has two sites connected to an MPLS/VPN provider. Each site has a WAN edge router and a core router, running OSPF between them. Your WAN edge routers run BGP with the provider edge routers.

![Lab topology](topology-2-sites.png)

In this lab exercise, you must establish connectivity between your sites so that the site routers (S1 and S2) can ping each other.

## Lab Configuration

If you're using *netlab, *you'll start with a preconfigured lab -- *netlab* will configure IP addressing, OSPF routing, and EBGP sessions. If you're using any other lab environment, you'll have to configure all of that manually. The following tables describe the OSPF and BGP setup; the _[Reference Information](#alt)_ section contains IP addressing information.

### BGP Routers and AS Numbers

| Node/ASN | Router ID | Advertised prefixes |
|----------|----------:|--------------------:|
| **AS65000** ||
| c1 | 10.0.0.1 |  |
| **AS65001** ||
| c2 | 10.0.0.2 |  |
| **AS65100** ||
| x1 | 10.0.0.10 |  |
| x2 | 10.0.0.11 |  |

### BGP Neighbors

| Node | Neighbor | Neighbor AS | Neighbor IPv4 |
|------|---------------------------|----------------------------:|--------------:|
| **c1** | x1 | 65100 | 10.1.0.2 |
| **c2** | x2 | 65100 | 10.1.0.10 |
| **x1** | x2 | 65100 | 10.0.0.11 |
|  | c1 | 65000 | 10.1.0.1 |
| **x2** | x1 | 65100 | 10.0.0.10 |
|  | c2 | 65001 | 10.1.0.9 |

### OSPF Setup

#### Area 1 (AS 65000)

| Router | Interface | IPv4 Address | Neighbor(s) |
|--------|-----------|-------------:|-------------|
| c1 | Loopback | 10.0.0.1/32 | |
|  | Ethernet2 | 10.1.0.13/30 | s1 |
| s1 | Loopback | 10.0.0.3/32 | |
|  | Ethernet1 | 10.1.0.14/30 | c1 |
|  | Ethernet2 | 172.16.0.3/24 | passive |

#### Area 2 (AS 65001)

| Router | Interface | IPv4 Address | Neighbor(s) |
|--------|-----------|-------------:|-------------|
| c2 | Loopback | 10.0.0.2/32 | |
|  | Ethernet2 | 10.1.0.17/30 | s2 |
| s2 | Loopback | 10.0.0.4/32 | |
|  | Ethernet1 | 10.1.0.18/30 | c2 |
|  | Ethernet2 | 172.16.1.4/24 | passive |

## Device Requirements {#req}

* Customer- and provider routers: use any device [supported by the _netlab_ BGP and OSPF configuration modules](https://netlab.tools/platforms/#platform-routing-support).
* You can do automated lab validation with Arista EOS or FRRouting running on the S1, S2, X1, and X2.

## Start the Lab

You can start the lab [on your own lab infrastructure](../1-setup.md) or in [GitHub Codespaces](https://github.com/codespaces/new/bgplab/bgplab) ([more details](../4-codespaces.md)):

* Change directory to `basic/5-redistribute`
* (Optional) enable the [extra tools you want to use](../5-tools.md)
* Execute **netlab up**
* Log into your devices with **netlab connect** and verify IP addresses, OSPF routing, and basic BGP configuration.

**Note:** *netlab* will configure IP addressing, OSPF routing, and EBGP sessions on your routers. If you're not using *netlab*, you must manually configure them.

## Configuration Tasks

You have to exchange OSPF routing information between the two sites using BGP. To get that done, you have to:

* Configure OSPF-to-BGP redistribution on C1 and C2, usually using a command similar to **redistribute ospf**[^PN] within the BGP configuration.
* Configure BGP-to-OSPF redistribution on C1 and C2, usually using a command similar to **redistribute bgp**[^AS] within the OSPF configuration.

!!! Warning
    Two-way redistribution between routing protocols could quickly become exceedingly complex. Advertising the default route into the edge routing protocol is often better than redistributing core routes. You should test this alternative as an optional part of the lab exercise. 

!!! Tip
    Not sure how to configure route redistribution on your device? You'll find pointers to the relevant vendor documentation in the [Further Reading](#further) section.

[^PN]: You might have to add the OSPF process number to the command.

[^AS]: You might have to add the BGP AS number to the command, depending on your devices. Some older platforms must be told to redistribute **subnets** into OSPF.

## Verification

You can use the **netlab validate** command if you use FRRouting or Arista EOS on S1, S2, X1, and X2. The following screenshot shows the validation results before the two-way redistribution was configured:

![](basic-redistribute-validate.png)

Do manual verification if the **netlab validate** command fails or you're using another network operating system on those routers.

The local OSPF prefixes you want to advertise to the remote site must be in your router's BGP table first. A command similar to **show ip bgp** is thus a good starting point; it's even better to use a command that displays only the locally-originated prefixes, such as **show ip bgp regexp ^$**. The following printout contains the information displayed on C1 running Arista EOS:

```
c1#show ip bgp regexp ^$
BGP routing table information for VRF default
Router identifier 10.0.0.1, local AS number 65000
Route status codes: s - suppressed contributor, * - valid, > - active, E - ECMP head, e - ECMP
                    S - Stale, c - Contributing to ECMP, b - backup, L - labeled-unicast
                    % - Pending BGP convergence
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI Origin Validation codes: V - valid, I - invalid, U - unknown
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  AIGP       LocPref Weight  Path
 * >      10.0.0.3/32            10.1.0.14             -       -          -       0       i
 * >      172.16.0.0/24          10.1.0.14             -       -          -       0       i

c1#show ip bgp
...

          Network                Next Hop              Metric  AIGP       LocPref Weight  Path
 * >      10.0.0.3/32            10.1.0.14             -       -          -       0       i
 * >      10.0.0.4/32            10.1.0.2              0       -          100     0       65100 65001 i
 * >      172.16.0.0/24          10.1.0.14             -       -          -       0       i
 * >      172.16.1.0/24          10.1.0.2              0       -          100     0       65100 65001 i
```

After validating the BGP table on C1 and C2, check that the BGP routes are redistributed into intra-site OSPF -- inspect the routing table and OSPF topology database on S1 and S2. This is what Arista EOS displays on S1:

```
s1>show ip route

VRF: default
Codes: C - connected, S - static, K - kernel,
       O - OSPF, IA - OSPF inter area, E1 - OSPF external type 1,
       E2 - OSPF external type 2, N1 - OSPF NSSA external type 1,
       N2 - OSPF NSSA external type2, B - Other BGP Routes,
       B I - iBGP, B E - eBGP, R - RIP, I L1 - IS-IS level 1,
       I L2 - IS-IS level 2, O3 - OSPFv3, A B - BGP Aggregate,
       A O - OSPF Summary, NG - Nexthop Group Static Route,
       V - VXLAN Control Service, M - Martian,
       DH - DHCP client installed default route,
       DP - Dynamic Policy Route, L - VRF Leaked,
       G  - gRIBI, RC - Route Cache Route

Gateway of last resort:
 O        10.0.0.1/32 [110/20] via 10.1.0.13, Ethernet1
 C        10.0.0.3/32 is directly connected, Loopback0
 O E2     10.0.0.4/32 [110/1] via 10.1.0.13, Ethernet1
 C        10.1.0.12/30 is directly connected, Ethernet1
 C        172.16.0.0/24 is directly connected, Ethernet2
 O E2     172.16.1.0/24 [110/1] via 10.1.0.13, Ethernet1
```

!!! tip
    Use the `netlab connect --show ip route` and `netlab connect --show ip ospf route` commands on FRRouting.
    
**Next:**

* You might encounter service providers that will give you the same BGP AS number for all sites. You can practice that scenario in the [Reuse a BGP AS Number Across Multiple Sites](../session/1-allowas_in.md) exercise.

## Further Reading {#further}

The following documents describe how to redistribute routes between routing protocols (you'll need that to redistribute OSPF routes into BGP and BGP routes into OSPF) and how to originate a default route into OSPF (the optional part of this lab exercise) on commonly used network devices. Junos does not have **redistribute** commands; you have to use export routing policies instead.

You'll find the documentation describing how to configure EBGP neighbors and the default EBGP policy (FRRouting and Cisco IOS XR) in the [Further Reading](1-session.md#further) section of the *[Configure a Single EBGP Session](1-session.md)* lab exercise.

| Platform | Configuration guidelines |
|----------|--------------------------|
| Cisco IOS XE | <ul><li>[Redistribute routes between routing protocols](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_iri-iprouting.html#:~:text=Device%28config%2Drouter%29%23%20redistribute%20ospf%202%201)</li><li>[Originate a default route into OSPF](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_iro-cfg-0.html#:~:text=Forces%20the%20ASBR%20to%20generate%20a%20default%20route%20into%20the%20OSPF%20routing%20domain)</li></ul> |
| Arista EOS | <ul><li>[Redistribute routes between routing protocols](https://www.arista.com/en/um-eos/eos-open-shortest-path-first-version-2#:~:text=Redistributing%20Static%20Routes) (the example redistributes static routes into OSPF; use **redistribute bgp** in OSPF and **redistribute ospf** in BGP)</li></ul> |
| FRRouting | <ul><li>[Redistribute routes between routing protocols](https://docs.frrouting.org/en/latest/bgp.html#:~:text=Redistribute%20routes%20from%20other%20protocols%20into%20BGP) (OSPF uses the same **redistribute** command)</li><li>[Originate a default route into OSPF](https://docs.frrouting.org/en/latest/ospfd.html#:~:text=Originate%20an%20AS%2DExternal%20%28type%2D5%29%20LSA%20describing%20a%20default%20route)</li></ul> |
| Cisco IOS XR (release 26.x) | <ul><li>[Redistribute routes between routing protocols](https://blog.ipspace.net/2025/11/iosxr-redistribute-config-mess/) (blog post; Cisco documentation describes redistribution only as routing policy attach points)</li><li>[Originate a default route into OSPF](https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5500/routing/26xx/configuration/guide/b-routing-cg-ncs5500-26xx/implementing-routing-policy.html#:~:text=The%20default%2Dinformation%20originate%20attach%20point%20allows%20the%20user%20to%20conditionally%20inject%20the%20default%20route)</li></ul> |
| Junos | <ul><li>[Redistribute routes with export routing policies](https://www.juniper.net/documentation/us/en/software/junos/routing-policy/topics/concept/policy-routing-policies-overview.html)</li></ul> |

You might also find these blog posts useful:

* [Combining BGP and IGP in an Enterprise Network](https://blog.ipspace.net/2022/03/bgp-igp-enterprise-network/) explains why two-way redistribution between BGP and an IGP is a bad idea and describes the alternatives, including advertising a default route into the IGP.
* [Inserting Default Route Into OSPF](https://blog.ipspace.net/2007/06/inserting-default-route-into-ospf/) describes how the **default-information originate** command inserts a default route into OSPF.

## Reference Information {#alt}

This lab uses a superset of the [4-router lab topology](../external/4-router.md). You can still use that topology without the S1/S2 routers and redistribute *connected* prefixes into BGP.

The following information might help you if you plan to build custom lab infrastructure:

### Lab Wiring

#### Point-to-Point Links

| Origin Device | Origin Port | Destination Device | Destination Port |
|---------------|-------------|--------------------|------------------|
| c1 | Ethernet1 | x1 | eth1 |
| x1 | eth2 | x2 | eth2 |
| c2 | Ethernet1 | x2 | eth3 |
| c1 | Ethernet2 | s1 | Ethernet1 |
| c2 | Ethernet2 | s2 | Ethernet1 |

#### Stub Links

| Origin Device | Origin Port | Description          |
|---------------|-------------|----------------------|
| s1 | Ethernet2 | s1 -> stub |
| s2 | Ethernet2 | s2 -> stub |

### Lab Addressing

| Node/Interface | IPv4 Address | IPv6 Address | Description |
|----------------|-------------:|-------------:|-------------|
| **c1** |  10.0.0.1/32 |  | Loopback |
| Ethernet1 | 10.1.0.1/30 |  | c1 -> x1 |
| Ethernet2 | 10.1.0.13/30 |  | c1 -> s1 |
| **c2** |  10.0.0.2/32 |  | Loopback |
| Ethernet1 | 10.1.0.9/30 |  | c2 -> x2 |
| Ethernet2 | 10.1.0.17/30 |  | c2 -> s2 |
| **x1** |  10.0.0.10/32 |  | Loopback |
| eth1 | 10.1.0.2/30 |  | x1 -> c1 |
| eth2 | 10.1.0.5/30 |  | x1 -> x2 |
| **x2** |  10.0.0.11/32 |  | Loopback |
| eth2 | 10.1.0.6/30 |  | x2 -> x1 |
| eth3 | 10.1.0.10/30 |  | x2 -> c2 |
| **s1** |  10.0.0.3/32 |  | Loopback |
| Ethernet1 | 10.1.0.14/30 |  | s1 -> c1 |
| Ethernet2 | 172.16.0.3/24 |  | s1 -> stub |
| **s2** |  10.0.0.4/32 |  | Loopback |
| Ethernet1 | 10.1.0.18/30 |  | s2 -> c2 |
| Ethernet2 | 172.16.1.4/24 |  | s2 -> stub |
