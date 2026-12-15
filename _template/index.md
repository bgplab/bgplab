# Lab Title

<!--
Copy this file to docs/<category>/<N>-<slug>.md, replace the placeholders
(Lab Title, category/N-slug, slug, node names...), and remove the comments and
the optional sections you don't need. The sample text and tables describe the
template topology (_template/topology.yml): RTR (the device you're configuring)
connected to two external routers (X1 and X2).

Optional author byline (only for labs written by other contributors):

By [Author Name](https://github.com/author)
{.author-byline }
-->

Introductory paragraph: what is the problem, and why should the reader care? The first paragraph is also used as the page description in llms.txt, so make it a self-contained summary of the lab exercise.

In this lab exercise, you'll ...

![Lab topology](topology-slug.png)

<!-- Use the following admonition for unfinished labs (in the "Upcoming" nav section)

!!! Tip
    This lab is still under development. Follow [blog.ipspace.net](https://blog.ipspace.net/) or [Ivan Pepelnjak on LinkedIn](https://www.linkedin.com/in/ivanpepelnjak/) to find out when it will be ready.
-->

<!-- Use the following admonition for challenge labs

!!! Expert
    This is an expert-level challenge lab. We expect you to know what you're doing -- all you'll get from us are a few hints and the verification guidelines.
-->

## Device Requirements {#req}

* Use any device [supported by the _netlab_ BGP configuration module](https://netlab.tools/platforms/#platform-routing-support) for your router and the external routers.
* _netlab_ can configure [default route origination](https://netlab.tools/plugins/bgp.session/#platform-support) on almost all supported devices. You'll have to configure BGP default route origination yourself if you want to use an unsupported device for X1.
* You can do automated lab validation with Arista EOS or FRRouting running on the external routers.

<!-- Alternatives and additions:

* The external routers have to support [BGP routing policies](https://netlab.tools/plugins/bgp.policy/#platform-support) (local preference, MED, AS-path prepending...).
* Use any device supported by the _netlab_ [OSPF](https://netlab.tools/module/ospf/#platform-support) and [BGP](https://netlab.tools/module/bgp/#platform-support) configuration modules for the routers in your lab.
* The hosts (H1 and H2) are Linux virtual machines or containers.
-->

## Start the Lab

You can start the lab [on your own lab infrastructure](../1-setup.md) or in [GitHub Codespaces](https://github.com/codespaces/new/bgplab/bgplab) ([more details](../4-codespaces.md)):

* Change directory to `category/N-slug`
* (Optional) enable the [extra tools you want to use](../5-tools.md)
* Execute **netlab up**
* Log into your device (RTR) with **netlab connect rtr** and verify that the IP addresses are configured on all its interfaces.

<!-- Optional: describe the initial lab configuration when RTR is not a blank slate

## Existing Device Configuration

* IPv4 addresses are configured on all lab devices ([details](#addr)).
* The external routers (X1 and X2) are preconfigured with their EBGP sessions to RTR ([details](#bgp)).
* X1 advertises the default route to RTR.

| Node | BGP AS |
|------|-------:|
| rtr  | 65000 |
| x1   | 65100 |
| x2   | 65101 |
-->

<!-- Optional: show the problem the student has to solve (establish the baseline)

## The Problem

Demonstrate the problem with printouts from the lab devices:

BGP table on X2 running FRRouting
{ .code-caption }
```
x2# show ip bgp
```
-->

## Configuration Tasks

Describe the configuration tasks, using generic commands (**router bgp**, **neighbor remote-as**) when the configuration differs between devices.

!!! Tip
    * Add hints and links to other lab exercises, for example: if you're using FRRouting on RTR, you might have to enable the BGP daemon first. You'll find more details in the [Configuring FRRouting](../basic/0-frrouting.md) lab.
    * Not sure how to configure this on your device? You'll find pointers to the relevant vendor documentation in the [Further Reading](#further) section.

## Verification

<!-- Use this paragraph and the screenshot for labs with validation tests -->

You can use the **netlab validate** command if you're using Arista EOS or FRRouting on the external routers. This is the printout you should get after completing the lab exercise:

![Validation results](category-slug-validate.png)

If that command fails or you're using another network operating system on the external routers, it's time to start a troubleshooting session.

Check the state of the BGP sessions with a command similar to **show ip bgp summary**. This is the printout you should get on Arista EOS:

BGP sessions on RTR running Arista EOS
{ .code-caption }
```
rtr#show ip bgp summary
```

**Next:**

* [Next Lab Title](N-slug.md)

<!-- Optional: background information, platform quirks, or a cheat sheet

## Behind the Scenes {#bds}

## Platform-Specific Behavior

## Cheating

If you're using Arista EOS, execute the **netlab config -l rtr cfg_name** command.
-->

## Further Reading {#further}

<!-- Use the lab-further-reading skill to create this section: a table of
per-platform vendor configuration links (one per configuration step) followed
by a few well-written blog posts. -->

The following documents describe how to ... on commonly used network devices:

| Platform | Configuration guidelines |
|----------|--------------------------|
| Arista EOS | <ul><li>[Configuration step](https://www.arista.com/en/um-eos/eos-border-gateway-protocol-bgp)</li></ul> |
| FRRouting | <ul><li>[Configuration step](https://docs.frrouting.org/en/latest/bgp.html)</li></ul> |

You might also find these blog posts useful:

* [Blog post title](https://blog.ipspace.net/) explains ...

## Reference Information

<!--
Create the tables with the 'netlab report' command after 'netlab create':

netlab report wiring.md            # Lab Wiring
netlab report addressing.md        # Lab Addressing
netlab report bgp-neighbor.md      # Optional: BGP Routing

Run 'netlab show reports' to get the list of available reports.

Use this sentence if the lab uses a subset of the 4-router topology:

This lab uses a subset of the [4-router lab topology](../external/4-router.md). The following information might help you if you plan to build custom lab infrastructure:
-->

### Lab Wiring

| Origin Device | Origin Port | Destination Device | Destination Port |
|---------------|-------------|--------------------|------------------|
| rtr | Ethernet1 | x1 | eth1 |
| rtr | Ethernet2 | x2 | eth1 |

**Note:** The interface names depend on the devices you use in the lab. The printout was generated with Arista EOS running on RTR and FRRouting running on X1 and X2.

### Lab Addressing {#addr}

| Node/Interface | IPv4 Address | IPv6 Address | Description |
|----------------|-------------:|-------------:|-------------|
| **rtr** |  10.0.0.1/32 |  | Loopback |
| Ethernet1 | 10.1.0.1/30 |  | rtr -> x1 |
| Ethernet2 | 10.1.0.5/30 |  | rtr -> x2 |
| **x1** |  10.0.0.10/32 |  | Loopback |
| eth1 | 10.1.0.2/30 |  | x1 -> rtr |
| **x2** |  10.0.0.11/32 |  | Loopback |
| eth1 | 10.1.0.6/30 |  | x2 -> rtr |

<!-- Optional: BGP Routing (netlab report bgp-neighbor.md)

### BGP Routing {#bgp}

| Node | Router ID/<br />Neighbor | Router AS/<br />Neighbor AS | Neighbor IPv4 |
|------|------------------|---------------------:|--------------:|
| **x1** | 10.0.0.10 | 65100 |
| | rtr | 65000 | 10.1.0.1 |
| **x2** | 10.0.0.11 | 65101 |
| | rtr | 65000 | 10.1.0.5 |
-->
