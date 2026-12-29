# Lab 03 – BGP Route Filtering (ACL, Prefix-List) & Soft-Reconfiguration

Filtering BGP routes in three ways: a standard **ACL** (matches the network only), a **prefix-list** (matches network + mask length), and **soft-reconfiguration inbound** to see what a neighbor really sent before the filter was applied.

> Built and tested in GNS3. Based on lesson 24 of the *BGP BootCamp* series by Mohamed Elhady; the notes below are my own write-up.

---

## Table of Contents

1. [Objectives](#objectives)
2. [ACL vs Prefix-List](#acl-vs-prefix-list)
3. [Part 1 – Route filter using an ACL](#part-1--route-filter-using-an-acl)
4. [Part 2 – Route filter using a prefix-list](#part-2--route-filter-using-a-prefix-list)
5. [Part 3 – Soft-reconfiguration inbound](#part-3--soft-reconfiguration-inbound)
6. [Troubleshooting](#troubleshooting)
7. [Interview Questions](#interview-questions)

---

## Objectives

| # | Task | Tool |
|---|------|------|
| 1 | Block one specific network received from an eBGP neighbor | Standard ACL + `distribute-list in` |
| 2 | Stop advertising prefixes longer than /27 to a neighbor | Prefix-list with `ge` + `neighbor ... prefix-list out` |
| 3 | See the routes a neighbor sent, including the filtered ones | `soft-reconfiguration inbound` |

---

## ACL vs Prefix-List

| | Standard ACL | Prefix-list |
|---|---|---|
| Matches | Network address only (wildcard mask, bit by bit) | Network **and** mask length |
| Can say "block anything longer than /27"? | No | Yes (`ge` / `le`) |
| Applied in BGP with | `distribute-list` | `neighbor ... prefix-list` |

Both lists end with an implicit **deny**, so a final `permit any` is needed to let everything else through.

---

## Part 1 – Route filter using an ACL

### Scenario

```
R6 (AS 600) ──── eBGP ──── R2 (AS 100)
 192.168.26.6              192.168.26.2
```

R6 advertises four loopback networks:

```
106.1.1.0/24
106.1.2.0/24
106.1.3.0/24
106.1.4.0/24
```

**Goal:** on R2, do not accept `106.1.3.0/24` from R6 (the session stays up).

### Configuration (R2)

```
access-list 3 deny   106.1.3.0 0.0.0.255
access-list 3 permit any

router bgp 100
 neighbor 192.168.26.6 distribute-list 3 in
```

- `deny 106.1.3.0 0.0.0.255` blocks that network.
- `permit any` is required, otherwise the implicit deny drops every other route.
- `in` filters the updates **received** from R6.

### Verification

Before the ACL, R2 learns all four networks:

![R2 BGP table before the ACL](images/acl-before.png)

After applying the ACL and resetting the session, `106.1.3.0/24` is gone:

![R2 BGP table after the ACL](images/acl-after.png)

---

## Part 2 – Route filter using a prefix-list

### Scenario

```
R7 (AS 700) ──── eBGP ──── R3 (AS 100)
 192.168.37.7              192.168.37.3
```

R7 advertises four loopback networks with different masks:

| Loopback | IP | Network advertised |
|----------|----|--------------------|
| Loopback101 | 175.1.1.1 /24 | `175.1.1.0/24` |
| Loopback102 | 175.1.2.33 /27 | `175.1.2.32/27` |
| Loopback103 | 175.1.3.17 /28 | `175.1.3.16/28` |
| Loopback104 | 175.1.4.9 /29 | `175.1.4.8/29` |

**Goal:** R7 must not advertise anything with a mask **longer than /27** to R3.

### Advertising the networks (R7)

The `network` command must match the connected prefix exactly, so I first checked the routing table:

![R7 connected routes](images/r7-connected-routes.png)

```
router bgp 700
 network 175.1.1.0 mask 255.255.255.0
 network 175.1.2.32 mask 255.255.255.224
 network 175.1.3.16 mask 255.255.255.240
 network 175.1.4.8 mask 255.255.255.248
 neighbor 192.168.37.3 remote-as 100
```

### Configuration (R7)

```
ip prefix-list P-LIST deny   175.1.0.0/16 ge 28
ip prefix-list P-LIST permit 0.0.0.0/0 le 32

router bgp 700
 neighbor 192.168.37.3 prefix-list P-LIST out
```

![R7 prefix-list and BGP configuration](images/r7-prefix-list-config.png)

| Line | Meaning |
|------|---------|
| `deny 175.1.0.0/16 ge 28` | Any prefix inside 175.1.0.0/16 whose length is **28 or longer** is denied |
| `permit 0.0.0.0/0 le 32` | Permit everything else (same role as `permit any`) |
| `out` | Filter what R7 **sends** to R3 |

`ge 28` means *greater than or equal to 28*, so the /28 itself is blocked as well.

> `le 32` matches every length up to /32. Using `ge 32` by mistake would only match /32 routes.

### Verification (R3)

Before the prefix-list, R3 learns all four networks:

![R3 BGP table before the prefix-list](images/prefix-list-before.png)

After the prefix-list, only the /24 and the /27 remain; the /28 and /29 were not advertised:

![R3 BGP table after the prefix-list](images/prefix-list-after.png)

---

## Part 3 – Soft-reconfiguration inbound

### The problem

After changing a filter or policy you normally refresh the session with `clear ip bgp * soft` so the neighbor re-sends its updates. 

### The feature

```
router bgp 100
 neighbor 192.168.37.7 soft-reconfiguration inbound
```

The router keeps an unfiltered copy of everything received from that neighbor:

```
Neighbor ──updates──▶ [full copy stored] ──filter──▶ BGP table
                      (extra memory)
```

### Verification

```
R3# show ip bgp neighbors 192.168.37.7 received-routes   ! everything the neighbor sent, before the filter
R3# show ip bgp                                          ! only what survived the filter
```

Before enabling the feature, `received-routes` returns a message that soft-reconfiguration is not configured. After enabling it, it lists everything received from the neighbor, including prefixes that an inbound filter on this router rejected.

To see the difference, apply the filter **inbound** on the receiving router (the filter in Part 2 is outbound on R7, so R3 never receives the filtered prefixes).

### Trade-off

It consumes memory (a full second copy of the neighbor's routes), so it is rarely used on large routers. Where Route Refresh is supported, `clear ip bgp * soft in` achieves a similar result without the extra memory. Use soft-reconfiguration mainly for **troubleshooting**.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `% BGP: Incorrect network or mask configured` | The address used in `network` is a host address (for example `175.1.1.1/24`) | Use the network address (`175.1.1.0`) |
| `network` accepted but the prefix is not advertised | No route with that exact prefix in the routing table (for example `175.1.2.0/27` while the loopback is `175.1.2.33/27`, whose network is `175.1.2.32`) | Check `show ip route connected` and copy the prefix exactly |
| `show ip bgp` on the neighbor is empty | Session not established, or nothing advertised | `show ip bgp summary`, then `show ip bgp neighbors <IP> advertised-routes` |
| All routes disappear after applying the ACL | Missing `permit any` | Add `access-list 3 permit any` |
| All routes disappear after applying the prefix-list | Final permit written with `ge 32` instead of `le 32` | Use `permit 0.0.0.0/0 le 32` |
| Filter changed but the table did not update | Session was not refreshed | `clear ip bgp <neighbor> soft in` (or `out`) |
| Routes show `*` without `>` right after the session comes up | Best-path calculation has not run yet | Wait a few seconds and run `show ip bgp` again |

---

## Interview Questions

**1. What is the difference between an ACL and a prefix-list in BGP filtering?**
An ACL matches only the network address (using a wildcard mask). A prefix-list matches the network and the mask length, and supports `ge` / `le`.

**2. What does `ge 28` mean?**
Match prefixes whose length is greater than or equal to 28.

**3. Why do you need `permit any` at the end?**
Every ACL and prefix-list has an implicit deny at the end.

**4. Why is a `network` statement accepted but the route is not advertised?**
BGP only advertises a prefix that exists in the routing table with the same address and mask.

**5. How do you see what a neighbor sent when part of it was filtered?**
Enable `soft-reconfiguration inbound`, then `show ip bgp neighbors <IP> received-routes`.

**6. Why is soft-reconfiguration rarely used?**
It stores a full copy of the neighbor's routes, which costs memory.

**7. Inbound or outbound filter: which one do you choose?**
Inbound to control what you accept; outbound to control what you advertise (for example, preventing a customer from leaking prefixes).
