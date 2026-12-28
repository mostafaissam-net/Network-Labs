# BGP Private AS Removal, Local AS & BFD

A hands-on BGP lab covering four tasks that a service provider commonly needs:

1. Remove private AS numbers from the AS-Path
2. Remove a private AS that sits **between two public ASes** (`all` and `replace-as`)
3. Change an AS number without touching the neighbor (**Local AS**, for acquisitions and migrations)
4. Detect neighbor failure in milliseconds with **BFD**

> Lab based on lesson 23 of the *BGP BootCamp* series by Mohamed Elhady (CCNA-CCNP-CCIE Labs).

---

## Table of Contents

1. [Topology](#topology)
2. [Task 1: Remove Private AS](#task-1-remove-private-as)
3. [Task 2: Remove Private AS Between Two Public ASes](#task-2-remove-private-as-between-two-public-ases)
4. [Task 3: Local AS (with replace-as)](#task-3-local-as-with-replace-as)
5. [Task 4: BFD](#task-4-bfd)
6. [Troubleshooting](#troubleshooting)
7. [Key Takeaways](#key-takeaways)
8. [Interview Questions](#interview-questions)

---

## Topology

![Topology](images/topology.png)

AS 100 is the service-provider core built in the Route Reflector lab (EIGRP underlay, iBGP). Tasks 1 and 2 use the chain R4, R8, R12 and R13. Tasks 3 and 4 use R1, R5 and R11 (left side of the topology).

```
   AS 100                AS 800                AS 65012 (private)         AS 900
     R4  ──────────────  R8  ────────────────  R12  ──────────────────  R13
  Lo0 4.0.0.0/8      (service provider)     Lo0 150.12.12.12/32     Lo0 150.13.13.13/32
        192.168.48.0/24      192.168.218.0/24          192.168.213.0/24
```

| Router | AS | Role |
|---|---|---|
| R4 | 100 | Core router (eBGP to R8) |
| R8 | 800 | Service provider, where the private AS is removed |
| R12 | 65012 | Customer with a **private** AS number |
| R13 | 900 | Customer with a public AS, behind R12 |

**Private AS range:** 64512 to 65534 (16-bit). These numbers must not appear on the public Internet.

---

## Task 1: Remove Private AS

**Scenario:** the service provider (R8) peers with a customer (R12) that uses a private AS. The private number is only meaningful between R8 and the customer, so it must not be advertised to other neighbors.

**Configuration on R8:**

```
router bgp 800
 neighbor 192.168.48.4  remote-as 100
 neighbor 192.168.218.12 remote-as 65012
 neighbor 192.168.48.4  remove-private-as
```

**Rules to remember:**

- `remove-private-as` always works in the **outbound** direction, and only toward **eBGP** neighbors.
- Without extra keywords it removes the private AS **only if every AS in the path is private**. A path that mixes private and public AS numbers is left unchanged. This is exactly what Task 2 addresses.

---

## Task 2: Remove Private AS Between Two Public ASes

**Scenario:** R13 (AS 900) sits behind R12 (AS 65012). From R8, the path to R13's prefix is `65012 900`: a private AS **in the middle** of public ones. The plain command does not remove it.

**Options on the neighbor command:**

| Command | Effect on the path R4 receives |
|---|---|
| `remove-private-as` | R12's prefix: private AS removed. R13's prefix: **private AS stays** (mixed path) |
| `remove-private-as all` | Removes **every** private AS in the path |
| `remove-private-as all replace-as` | **Replaces** each private AS with the local AS (800), keeping the path length |

**Final configuration on R8:**

```
router bgp 800
 bgp log-neighbor-changes
 neighbor 192.168.48.4 remote-as 100
 neighbor 192.168.48.4 remove-private-as all replace-as
 neighbor 192.168.218.12 remote-as 65012
```

![R8 BGP configuration](images/r8-bgp-config.png)

**Result on R4:**

![R4 BGP table](images/r4-bgp-table.png)

| Prefix | AS-Path seen on R4 | Explanation |
|---|---|---|
| 150.12.12.12/32 | `800 800` | R12's private AS 65012 replaced with 800, plus R8's own AS added when advertising |
| 150.13.13.13/32 | `800 800 900` | The private AS in the middle was replaced; the public AS 900 is untouched |

The private AS 65012 no longer appears anywhere on R4.

---

## Task 3: Local AS (with replace-as)

**Scenario (acquisition):** R11 belongs to a company that was acquired, so its AS number changes from **110** to **1110**. R5 (AS 500) is a neighbor owned by someone else, and its configuration must **not** change.

```
R1 (AS 100) ──── R5 (AS 500) ──── R11 (AS 110 → AS 1110)
```

**Problem:** if R11 simply changes its AS, R5 still expects `remote-as 110`, so the session drops.

**Solution (configured on R11 only):**

Step 1: keep the session up by telling R5 that R11 is still AS 110.

```
router bgp 1110
 neighbor <R5-IP> remote-as 500
 neighbor <R5-IP> local-as 110
```

The session comes back, but the AS-Path now contains **both** numbers (old and new).

Step 2: hide the new AS number.

```
router bgp 1110
 neighbor <R5-IP> local-as 110 no-prepend replace-as
```

| Option | Meaning |
|---|---|
| `local-as 110` | Present AS 110 to this neighbor |
| `no-prepend` | Do not prepend the local-as to routes **received** from this neighbor |
| `replace-as` | Prepend **only** the local-as to routes sent to this neighbor, so the real (new) AS is hidden |

**Result:** the neighbors see only the old AS number (110). The new AS is invisible to them.

**Why it matters:** during mergers and migrations you avoid asking every peer to change its configuration at the same time.

> The neighbor side (R5) is unchanged: `neighbor <R11-IP> remote-as 110`.

---

## Task 4: BFD

**Problem:** BGP is slow to notice that a neighbor died. The default hold time is 180 seconds, and a silent failure (the link stays up but traffic is dropped) is only detected when it expires.

**BFD (Bidirectional Forwarding Detection)** sends very small hello packets at a high rate and reports a failure to the routing protocols within milliseconds.

```
Without BFD:  failure ──► wait for hold timer (up to 180 s) ──► session down
With BFD:     failure ──► 3 missed hellos (~150 ms) ──► BFD tells BGP ──► session down at once
```

**Configuration (on both routers, here R1 and R5):**

```
interface <interface-facing-the-neighbor>
 bfd interval 50 min_rx 50 multiplier 3

router bgp 100
 neighbor <R5-IP> fall-over bfd
```

| Parameter | Meaning |
|---|---|
| `interval 50` | Send a BFD packet every 50 ms |
| `min_rx 50` | Expect a packet from the neighbor every 50 ms |
| `multiplier 3` | Declare the neighbor dead after 3 missed packets (3 x 50 = **150 ms**) |
| `fall-over bfd` | Tell BGP to use BFD for this neighbor |

**Verification:**

```
show bfd neighbors
show ip bgp neighbors <R5-IP> | include BFD
```

**Things to know:**

- BFD is **protocol independent**. It only reports failure. Each protocol must be told to use it (`fall-over bfd` for BGP, `ip ospf bfd` for OSPF, `bfd all-interfaces` for EIGRP).
- Configure BFD on the **physical link** toward the neighbor. A loopback never goes down by itself.
- For iBGP sessions built on loopbacks (as in the Route Reflector lab), the usual design is to run BFD with the **IGP** on the physical links. The IGP reconverges in milliseconds and the BGP session survives over the remaining path.
- Both ends must be configured. Until the neighbor is configured, the BFD session shows **Down**.
- In emulators with limited CPU, very aggressive timers can cause false flaps. If the session is unstable, raise the interval (for example 300 ms).

---

## Troubleshooting

| Symptom | Cause / Fix |
|---|---|
| `% Invalid input detected` on `remove-private-as all` | The IOS image on the router does not support the `all` keyword. It was rejected on a Cisco 3700 (older IOS) image. Fixed by replacing R8 with a router running a newer IOS version |
| `% Unrecognized command` on `neighbor X remove private-as` | Typo: the command is `remove-private-as` (with a hyphen) |
| Private AS still visible after `remove-private-as` | The path mixes private and public AS numbers. Use `all` (and `replace-as` to keep the path length) |
| Nothing changes after configuring | Run `clear ip bgp * soft out` (or `clear ip bgp *`) so the outbound update is resent |
| BGP session drops after changing the AS number | The neighbor still expects the old AS. Add `neighbor <ip> local-as <old-AS>` |
| BFD neighbor stays `Down` | The other side is not configured yet, or the interface/neighbor addresses do not match |

---

## Key Takeaways

- Private AS numbers (64512 to 65534) must be removed before routes reach the public Internet. `remove-private-as` works outbound, toward eBGP neighbors only.
- The plain command fails on mixed private/public paths. `all` removes every private AS, and `replace-as` keeps the path length by substituting the local AS.
- `local-as` lets a router present an old AS number to one neighbor, which is what makes AS migrations painless. `no-prepend replace-as` hides the new number.
- BFD cuts failure detection from minutes to milliseconds, but only protocols that are explicitly linked to it react.

---

## Interview Questions

1. What is a private AS number and what range is it in?
2. Why does `remove-private-as` fail when the path has public and private AS numbers, and how do you solve it?
3. What is the difference between `remove-private-as all` and `remove-private-as all replace-as`?
4. In which direction does `remove-private-as` work, and toward which type of neighbor?
5. What problem does `local-as` solve, and when would you use `no-prepend` and `replace-as`?
6. Why is the default BGP failure detection slow, and how does BFD fix it?
7. If BFD is configured on an interface, will OSPF also go down quickly? Why or why not?
8. For iBGP sessions on loopbacks, where would you enable BFD, and why?
