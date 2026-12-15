---
description: "Hands-on BGP labs on a platform of your choice: EBGP and IBGP sessions, AS-path manipulation, load balancing, routing policies, and challenge labs."
title: Labs Overview
---
# Open-Source BGP Configuration Labs

This series of BGP hands-on labs will help you master numerous aspects of EBGP, IBGP, and BGP routing policy configuration on a [platform of your choice](https://netlab.tools/platforms/#platform-routing-support)[^PC], including:

* Arista EOS
* Aruba AOS-CX
* Cisco ASAv, IOSv, IOS XE, IOS XR and Nexus OS
* Dell OS10
* FRRouting
* Juniper vSRX, vMX and vPTX
* MikroTik RouterOS
* Nokia SR OS and SR Linux
* Vyatta VyOS

[^PC]: Some assembly required: the virtual machines or containers that we recommend to use as external BGP speakers are easy to download, but you'll have to build a Vagrant box or install a vendor-supplied Vagrant box or Docker container image for most other platforms. See [installation and setup](1-setup.md) for details.

Dozens of labs are already waiting for you (with more [coming soon](3-upcoming.md)), but if this is your first visit to this site, you should start with the [Installation and Setup](1-setup.md) documentation or [run BGP labs in GitHub Codespaces](4-codespaces.md).

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/bgplab/bgplab)

Finally, if the labs helped you master BGP, please [pay it forward](https://en.wikipedia.org/wiki/Pay_it_forward) -- [make the lab exercises better](6-contribute.md#config), or [contribute your own scenarios](6-contribute.md#lab).

## Deploy BGP in Your Network

In the first set of the BGP labs, you'll master these skills:

* [Configure and monitor routing daemons on FRRouting](basic/0-frrouting.md)
* [Configure BGP sessions and advertise IPv4 and IPv6 prefixes](basic/index.md#simple)
* [Protect BGP sessions](basic/index.md#protect)
* [Run BGP in networks with more than one BGP router](basic/index.md#ibgp)
* [Manipulate BGP AS numbers or AS paths](basic/index.md#aspath) with nerd knobs like **as-override** and **local-as**
* [Implement load balancing](basic/index.md#lb) within an autonomous system and across EBGP neighbors
* [Configure advanced BGP features](basic/index.md#advanced) like BFD or BGP route aggregation.

## BGP Routing Policies {#policy}

These lab exercises will help you master the basic tools you can use to build BGP routing policies that will:

* [Filter BGP Updates](policy/index.md#filter)
* [Adjust Outgoing Traffic Flow](policy/index.md#egress)
* [Influence Incoming Traffic Flow](policy/index.md#ingress)

Once you've mastered the basics, continue with [more complex routing policies](policy/index.md#complex).

## Challenge Labs

Mastered the fundamentals and the nerd knobs? Want to tickle your gray cells? Try out the challenge labs:

* [Using Bird BGP Daemon as a BGP Route Reflector](challenge/01-bird-rr.md)
* [BGP Graceful Shutdown](challenge/03-graceful-shutdown.md)
* [Stop the Propagation of Configuration Errors](challenge/04-block-fat-fingers.md)
* [Merge Networks Using Different BGP AS Numbers](challenge/20-merge-as.md)
* [Minimize the Forwarding Table on BGP Routers](challenge/30-reduce-fib.md)
* [Implement BGP-Free Core in a Transit Network](challenge/40-mpls-core.md)
