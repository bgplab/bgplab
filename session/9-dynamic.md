---
description: "Configure dynamic EBGP and IBGP peers on a hub router so it accepts BGP sessions from any neighbor within a specified IP prefix."
---
# Dynamic BGP Peers

Unless you have a fully automated network provisioning system, configuring BGP neighbors on routers with hundreds or thousands of neighbors can become cumbersome. Fortunately, most BGP implementations support *dynamic peers*; when configuring them on a BGP router, it accepts any incoming TCP session on port 179 as long as it matches an IP prefix, an IP access-control list, or a prefix list.

!!! Warning
    When deployed incorrectly, dynamic BGP peers could become a huge security risk. Use BGP security mechanisms like MD5 passwords and GTSM to stop an intruder from connecting to your BGP router from outside of your network.

Dynamic BGP peers make sense in these scenarios:

* Route reflectors with many clients,
* Route servers,
* Hubs in large VPN deployments,
* Leaf switches running BGP with servers or virtual machines.

In this lab exercise, you'll configure two types of dynamic peers on a hub router: EBGP peers (spoke sites) and IBGP peers (core routers). We'll use the same BGP AS number on all spoke sites (see [Reuse a BGP AS Number Across Multiple Sites](1-allowas_in.md) for an explanation of that design decision).

![Lab topology](topology-dynamic-peers.png)

## Existing Device Configuration

The routers in your lab use the following BGP AS numbers. The external routers and the hub router advertise IPv4 prefixes.

| Node/ASN | Router ID | Advertised prefixes |
|----------|----------:|--------------------:|
| **AS65000** ||
| c1 | 10.0.0.4 |  |
| c2 | 10.0.0.5 |  |
| hub | 10.0.0.1 | 192.168.42.0/24 |
| **AS65100** ||
| s1 | 10.0.0.2 | 10.0.0.2/32 |
| s2 | 10.0.0.3 | 10.0.0.3/32 |

These BGP neighbors are configured in your lab. Please note that the Hub router has no neighbors; you will use the *dynamic BGP neighbors* functionality to establish BGP sessions with all the other lab routers.

| Node | Router ID /<br />Neighbor | Router AS/<br />Neighbor AS | Neighbor IPv4 |
|------|---------------------------|----------------------------:|--------------:|
| **c1** | 10.0.0.4 | 65000 |
| | hub | 65000 | 10.0.0.1 |
| | c2 | 65000 | 10.0.0.5 |
| **c2** | 10.0.0.5 | 65000 |
| | hub | 65000 | 10.0.0.1 |
| | c1 | 65000 | 10.0.0.4 |
| **s1** | 10.0.0.2 | 65100 |
| | hub | 65000 | 172.16.42.1 |
| **s2** | 10.0.0.3 | 65100 |
| | hub | 65000 | 172.16.42.1 |

Hub, C1, and C2 also run OSPF in the backbone area.

## Device Requirements {#req}

* Use any device [supported by the _netlab_ BGP and OSPF configuration modules](https://netlab.tools/platforms/#platform-routing-support) for the lab routers.
* If you run Arista EOS, Cisco IOS, or FRRouting on S1, S2, C1, and C2, you can use the **netlab config** command to turn BGP sessions on or off. You will have to do that manually on other devices.
* You can do automated lab validation with Arista EOS or FRRouting running on S1, S2, C1, and C2.

## Start the Lab

You can start the lab [on your own lab infrastructure](../1-setup.md) or in [GitHub Codespaces](https://github.com/codespaces/new/bgplab/bgplab) ([more details](../4-codespaces.md)):

* Change directory to `session/9-dynamic`
* (Optional) enable the [extra tools you want to use](../5-tools.md)
* Execute **netlab up**
* Log into the Hub router with the **netlab connect hub** command and verify its IP addresses and OSPF neighbors.

## Configuration Tasks

Configuring dynamic BGP neighbors is usually a two-step process:

* Configure a peer group to define the dynamic neighbor's characteristics. In this lab, you'll have to define two peer groups, one for IBGP sessions and another one for EBGP sessions.

!!! tip
    Revisit: 
    
    * [Establish an IBGP Session](../ibgp/1-edge.md) lab if you have a problem configuring IBGP sessions.
    * [BGP Session Templates](6-templates.md) lab if you're struggling with peer groups.
    
    You may also need to activate the IPv4 address family in the newly created peer groups.

* Configure the BGP router to accept incoming TCP sessions on port 179 from an IP address range with a configuration command similar to **bgp listen**. You'll have to tie the allowed IP address range to a peer group to tell your router which parameters to use for a dynamic BGP neighbor.

Use the following IP address ranges:

| Address range  | Peer group                  |
|----------------|-----------------------------|
| 10.0.0.0/24    | IBGP sessions               |
| 172.16.42.0/24 | EBGP sessions with AS 65100 |

## Verification

You can use the **netlab validate** command if you use Arista EOS or FRRouting on S1, S2, C1, and C2. The validation tests check:

* The state of the BGP session between those routers and the Hub router.
* Whether those routers receive the loopback IPv4 prefix from the Hub router.

![](session-dynamic-validate.png)

You can also validate your work on the Hub router:

* Check the state of the BGP sessions with a command similar to **show ip bgp summary**. You should see four BGP neighbors, two from AS 65000 and two from AS 65100.

```
$ netlab connect -q hub --show ip bgp sum

IPv4 Unicast Summary:
BGP router identifier 10.0.0.1, local AS number 65000 VRF default vrf-id 0
BGP table version 3
RIB entries 5, using 480 bytes of memory
Peers 4, using 52 KiB of memory
Peer groups 2, using 128 bytes of memory

Neighbor         V         AS   MsgRcvd   MsgSent   TblVer  InQ OutQ  Up/Down State/PfxRcd   PfxSnt Desc
*s1(172.16.42.2) 4      65100        42        43        3    0    0 00:01:52            1        3 FRRouting/10.0.1_git
*s2(172.16.42.3) 4      65100        42        43        3    0    0 00:01:52            1        3 FRRouting/10.0.1_git
*c1(10.0.0.4)    4      65000        44        47        3    0    0 00:02:05            0        3 FRRouting/10.0.1_git
*c2(10.0.0.5)    4      65000        44        47        3    0    0 00:02:04            0        3 FRRouting/10.0.1_git

Total number of neighbors 4
* - dynamic neighbor
4 dynamic neighbor(s), limit 100
```

* Check the BGP table on the Hub router with a command similar to **show ip bgp**. You should see the prefixes advertised by S1 and S2 as well as the local prefix:

```
$ netlab connect -q hub --show ip bgp
BGP table version is 3, local router ID is 10.0.0.1, vrf id 0
Default local pref 100, local AS 65000
Status codes:  s suppressed, d damped, h history, * valid, > best, = multipath,
               i internal, r RIB-failure, S Stale, R Removed
Nexthop codes: @NNN nexthop's vrf id, < announce-nh-self
Origin codes:  i - IGP, e - EGP, ? - incomplete
RPKI validation codes: V valid, I invalid, N Not found

    Network          Next Hop            Metric LocPrf Weight Path
 *> 10.0.0.2/32      172.16.42.2(s1)          0             0 65100 i
 *> 10.0.0.3/32      172.16.42.3(s2)          0             0 65100 i
 *> 192.168.42.0/24  0.0.0.0(hub)             0         32768 i

Displayed 3 routes and 3 total paths
```

## Impact of BGP Session Loss

A router using dynamic BGP neighbors usually removes all neighbor-related information once a BGP session with the neighbor is lost. You can shut down a BGP neighbor on another router to see how the hub router responds to BGP session loss.

!!! tip
    You can use the **netlab config** command to shut down the BGP session with the Hub router if you're running Arista EOS, Cisco IOS, or FRRouting on the other routers:
    
    * Use `netlab config disable --limit c1`[^RC1] to shut down the BGP session
    * Use `netlab config enable --limit c1` to reenable it.

[^RC1]: Replace **c1** with any other node name if needed

For example, after shutting down the BGP session with the Hub router on C1, you could observe the following BGP logging messages on the Hub router running Arista EOS:

```
Bgp: %BGP-3-NOTIFICATION: received from neighbor 10.0.0.4 (VRF default AS 65000) 6/2 (Cease/administrative shutdown) reason:
Bgp: %BGP-5-ADJCHANGE: peer 10.0.0.4 (VRF default AS 65000) old state Established event RecvNotify new state Idle
```

However, even though the BGP log message claims the BGP neighbor is now in the *Idle* state, the neighbor is no longer visible in the list of BGP neighbors (printout from Arista EOS):

```
hub#show ip bgp summary
BGP summary information for VRF default
Router identifier 10.0.0.1, local AS number 65000
Neighbor Status Codes: m - Under maintenance
  Neighbor    V AS           MsgRcvd   MsgSent  InQ OutQ  Up/Down State   PfxRcd PfxAcc
  10.0.0.5    4 65000           1881      2210    0    0 01:33:54 Estab   1      1
  172.16.42.2 4 65100           1832      2146    0    0 01:31:15 Estab   1      1
  172.16.42.3 4 65100           1832      2147    0    0 01:31:15 Estab   1      1
```

!!! warning
    Do not use dynamic BGP neighbors if you want to use BGP operational data (for example, **show** command printouts or SNMP information) to find failed BGP sessions.

## Further Reading {#further}

You might find these blog posts useful:

* [Scaling BGP-Based DMVPN Networks](https://blog.ipspace.net/2014/03/scaling-bgp-based-dmvpn-networks/) (also mentioned in the [Reuse a BGP AS Number Across Multiple Sites](1-allowas_in.md#further) lab exercise) explains how to use dynamic BGP neighbors on a hub router with numerous spoke sites.
* [Will Network Devices Reject BGP Sessions from Unknown Sources?](https://blog.ipspace.net/2023/10/reject-unknown-bgp-session/) tests how network devices handle TCP sessions from IP addresses that are not configured as BGP neighbors -- the reason you have to be careful when configuring dynamic BGP peers.

## Reference Information

The following information might help you if you plan to build custom lab infrastructure:

### Lab Wiring

**Point-to-Point Links**

| Origin Device | Origin Port | Destination Device | Destination Port |
|---------------|-------------|--------------------|------------------|
| hub | Ethernet2 | c1 | eth1 |
| hub | Ethernet3 | c2 | eth1 |
| c1 | eth2 | c2 | eth2 |

**LAN Links**

| Origin Device | Origin Port | Link Name (NET) | Description          |
|---------------|-------------|-----------------|----------------------|
| hub | Ethernet1 | rs_1 | Carrier Ethernet |
| s1 | eth1 | rs_1 | Carrier Ethernet |
| s2 | eth1 | rs_1 | Carrier Ethernet |

### Lab Addressing

| Node/Interface | IPv4 Address | IPv6 Address | Description |
|----------------|-------------:|-------------:|-------------|
| **c1** |  10.0.0.4/32 |  | Loopback |
| eth1 | 10.1.0.1/30 |  | c1 -> hub |
| eth2 | 10.1.0.9/30 |  | c1 -> c2 |
| **c2** |  10.0.0.5/32 |  | Loopback |
| eth1 | 10.1.0.5/30 |  | c2 -> hub |
| eth2 | 10.1.0.10/30 |  | c2 -> c1 |
| **hub** |  10.0.0.1/32 |  | Loopback |
| Ethernet1 | 172.16.42.1/24 |  | Carrier Ethernet |
| Ethernet2 | 10.1.0.2/30 |  | hub -> c1 |
| Ethernet3 | 10.1.0.6/30 |  | hub -> c2 |
| **s1** |  10.0.0.2/32 |  | Loopback |
| eth1 | 172.16.42.2/24 |  | Carrier Ethernet |
| **s2** |  10.0.0.3/32 |  | Loopback |
| eth1 | 172.16.42.3/24 |  | Carrier Ethernet |
