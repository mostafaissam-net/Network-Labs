# BGP Route Reflector Lab: Neighbors, Peer-Groups, Dynamic Neighbors & Redundancy

A hands-on lab that solves the **iBGP full-mesh problem** with **Route Reflectors (RR)**.
The lab builds an iBGP design inside AS 100 and configures the Route Reflector in three ways, from the most manual to the most scalable, then adds a second RR for redundancy.

> Lab based on lesson 22 of the *BGP BootCamp* series by Mohamed Elhady (CCNA-CCNP-CCIE Labs).

---

## Table of Contents

1. [Objectives](#objectives)
2. [Topology](#topology)
3. [Addressing Plan](#addressing-plan)
4. [Background: Why Route Reflectors?](#background-why-route-reflectors)
5. [Lab Steps](#lab-steps)
6. [Method Comparison](#method-comparison)
7. [Verification](#verification)
8. [Troubleshooting](#troubleshooting)
9. [Key Takeaways](#key-takeaways)
10. [Interview Questions](#interview-questions)

---

## Objectives

- Understand the **iBGP split-horizon** rule and why it forces a full mesh.
- Build iBGP sessions between **loopback** interfaces over an EIGRP underlay.
- Configure a Route Reflector using three methods:
  1. Individual `neighbor` commands
  2. `peer-group`
  3. **Dynamic neighbors** (`bgp listen range`)
- Add a **second Route Reflector** for redundancy.
- Verify that every router learns the routes of every other router.

---

## Topology

![Topology](images/topology.png)

| Item | Detail |
|---|---|
| Autonomous System | **AS 100** |
| IGP (underlay) | **EIGRP 100** |
| Route Reflectors | **R9** (`10.1.1.9`) and **R10** (`10.1.1.10`) |
| RR Clients | **R1, R2, R3, R4** |
| External ASes (for later labs) | AS500 (R5), AS600 (R6), AS700 (R7), AS800 (R8) and stub ASes 65011 / 65012 |

Each of R1-R4 has **two links**: one to R9 and one to R10. This gives two physical paths and two RRs.

---

## Addressing Plan

### Loopbacks

| Router | Loopback10 (iBGP peering, /32) | Loopback0 (simulated external network, /8) |
|---|---|---|
| R1 | 10.1.1.1 | 1.1.1.1/8 |
| R2 | 10.1.1.2 | 2.2.2.2/8 |
| R3 | 10.1.1.3 | 3.3.3.3/8 |
| R4 | 10.1.1.4 | 4.4.4.4/8 |
| R9 (RR) | 10.1.1.9 | - |
| R10 (RR) | 10.1.1.10 | - |

- **Loopback10** is used only to build the BGP sessions (it is advertised in EIGRP).
- **Loopback0** on R1-R4 simulates a network learned from an external AS. It is advertised into **BGP**, not into EIGRP.

### Point-to-point links

The last octet of each address is the router number.

| Link | Subnet | Interfaces |
|---|---|---|
| R9 - R1 | 192.168.19.0/24 | R9 f0/0 - R1 f2/0 |
| R9 - R2 | 192.168.29.0/24 | R9 f2/0 - R2 f2/0 |
| R9 - R3 | 192.168.39.0/24 | R9 f2/1 - R3 f2/0 |
| R9 - R4 | 192.168.49.0/24 | R9 f3/0 - R4 f2/0 |
| R10 - R1 | 192.168.101.0/24 | R10 f0/0 - R1 f2/1 |
| R10 - R2 | 192.168.102.0/24 | R10 f2/0 - R2 f2/1 |
| R10 - R3 | 192.168.103.0/24 | R10 f2/1 - R3 f2/1 |
| R10 - R4 | 192.168.104.0/24 | R10 f3/0 - R4 f2/1 |

---

## Background: Why Route Reflectors?

**iBGP split horizon:** a route learned from an iBGP peer is **never advertised to another iBGP peer**. This prevents routing loops inside one AS.

```
R2 (net 10) ──► R1 ◄── R3 (net 20)
```

R1 learns both networks but keeps them to itself. R2 never learns net 20, and R3 never learns net 10.

**Option 1: Full mesh.** Every router peers with every other router.
The number of sessions grows as `n(n-1)/2`, so 10 routers need 45 sessions, and every new router means touching all the others.

**Option 2: Route Reflector.** A central router *reflects* routes between its clients.
Each client peers only with the RR, so the number of sessions grows linearly.

```
R1 ┐
R2 ┤
R3 ┼──► [ RR ] ──► reflects routes to all clients
R4 ┘
```

---

## Lab Steps

> The configurations below are sample configs that match the lab design. Adjust interface names and `network` statements to your own setup.

### Step 1: EIGRP underlay

**Goal:** every router must reach every other router's Loopback10, because the BGP sessions are built between loopbacks.

```
router eigrp 100
 network 10.0.0.0 0.255.255.255
 network 192.168.0.0 0.0.255.255
```

- Only the **Loopback10** range and the link subnets go into EIGRP.
- **Loopback0 (1.0.0.0/8 ...) is intentionally not advertised in EIGRP**, because it simulates an external network that must travel through BGP.

Verify:

```
show ip route eigrp
ping 10.1.1.9 source Loopback10
```

### Step 2: iBGP sessions on the clients (R1-R4)

Every client peers with both Route Reflectors, using loopbacks.

```
router bgp 100
 neighbor 10.1.1.9  remote-as 100
 neighbor 10.1.1.9  update-source Loopback10
 neighbor 10.1.1.10 remote-as 100
 neighbor 10.1.1.10 update-source Loopback10
```

| Command | Why |
|---|---|
| `remote-as 100` | Same AS number means iBGP |
| `neighbor <loopback>` | Loopbacks stay up as long as any path exists. A session built on one link dies with that link |
| `update-source Loopback10` | The RR expects packets sourced from the loopback address. Without it the session never comes up |

No `ebgp-multihop` is needed because this is iBGP.

### Step 3: Advertise the networks into BGP

On each client, advertise its Loopback0 network:

```
router bgp 100
 network 1.0.0.0 mask 255.0.0.0      ! R1  (R2: 2.0.0.0, R3: 3.0.0.0, R4: 4.0.0.0)
```

The `network` command must match the **exact prefix and mask** in the routing table.
Loopback `1.1.1.1/8` appears in the table as the connected route `1.0.0.0/8`, so that is what you advertise (not `1.1.1.1`).

### Step 4: Route Reflector, Method 1 (individual `neighbor` commands)

On **R9**:

```
router bgp 100
 neighbor 10.1.1.1 remote-as 100
 neighbor 10.1.1.1 update-source Loopback10
 neighbor 10.1.1.1 route-reflector-client
 neighbor 10.1.1.2 remote-as 100
 neighbor 10.1.1.2 update-source Loopback10
 neighbor 10.1.1.2 route-reflector-client
 ! ... same for 10.1.1.3 and 10.1.1.4
```

**Drawback:** every command is repeated per neighbor. With a password or any other option, the line count grows again.

### Step 5: Route Reflector, Method 2 (peer-group)

Define the settings once on a group, then add each neighbor to it:

```
router bgp 100
 neighbor RR-CLIENTS peer-group
 neighbor RR-CLIENTS remote-as 100
 neighbor RR-CLIENTS update-source Loopback10
 neighbor RR-CLIENTS route-reflector-client
 neighbor 10.1.1.1 peer-group RR-CLIENTS
 neighbor 10.1.1.2 peer-group RR-CLIENTS
 neighbor 10.1.1.3 peer-group RR-CLIENTS
 neighbor 10.1.1.4 peer-group RR-CLIENTS
```

Any extra option (for example a password) is added **once on the group** and applies to all members.

### Step 6: Route Reflector, Method 3 (dynamic neighbors)

The RR listens for any peer in a range and applies the peer-group settings automatically. There are no per-neighbor lines at all:

```
router bgp 100
 neighbor RR-CLIENTS peer-group
 neighbor RR-CLIENTS remote-as 100
 neighbor RR-CLIENTS update-source Loopback10
 neighbor RR-CLIENTS route-reflector-client
 bgp listen range 10.1.1.0/24 peer-group RR-CLIENTS
```

Notes:

- The **client** still initiates the session, so the clients keep their normal `neighbor <RR>` lines. The RR only listens.
- All client loopbacks **must fall inside the listen range**. This is a **design decision** that has to be planned from the start. If the loopbacks are not in one range, use the peer-group method instead.
- Dynamic peers show with a `*` in `show ip bgp summary`.

### Step 7: Redundancy with a second Route Reflector (R10)

- R10 gets the same RR configuration as R9.
- Every client already peers with **both** R9 and R10 (Step 2).
- R9 and R10 are configured as **clients of each other**.

If one RR fails, the other keeps reflecting routes and no client loses reachability.

---

## Method Comparison

| | Neighbor command | Peer-group | Dynamic neighbors |
|---|---|---|---|
| Lines per new client | 3+ | 1 | **0** |
| Shared options (password...) | Repeated on each neighbor | Once on the group | Once on the group |
| Loopbacks must share a range | No | No | **Yes** |
| Best for | Very small setups | Most designs | Large, well-planned designs |

---

## Verification

```
show ip bgp summary          ! sessions Established, '*' marks dynamic neighbors
show ip bgp                  ! every router should see all four 1.0.0.0/8 ... 4.0.0.0/8 networks
show ip route eigrp          ! underlay: loopbacks reachable
ping 10.1.1.9 source Loopback10
```

**Before the RR:** each client sees only its own network.
**After the RR:** each client sees the networks of all other clients.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Session stays `Idle` or `Active` | Loopbacks not reachable. Check EIGRP and `ping ... source Loopback10` |
| Session never comes up although ping works | Missing `update-source Loopback10` on one side, or wrong `remote-as` |
| Network not advertised | `network` mask does not match the routing table (use `1.0.0.0 mask 255.0.0.0`, not `1.1.1.1`) |
| Dynamic neighbor rejected | Client loopback is outside the `bgp listen range` |
| Log: `neighbor X Down RR client config change` | Expected. Adding or removing `route-reflector-client` resets the session once. It comes back up by itself |

---

## Key Takeaways

- iBGP split horizon prevents re-advertising iBGP-learned routes to other iBGP peers, which is why a full mesh (or RRs) is needed.
- Route Reflectors scale linearly, full meshes quadratically.
- Peer on **loopbacks** for resilience, and always set `update-source`.
- Peer-groups remove repeated configuration. Dynamic neighbors remove per-neighbor configuration entirely, but need a planned addressing range.
- Always deploy **two RRs** so the control plane has no single point of failure.
- The underlay (IGP) must work before BGP is configured.

---

## Interview Questions

1. Why does iBGP need a full mesh, and how do Route Reflectors solve it?
2. What is the iBGP split-horizon rule, and why does it exist?
3. Why peer on loopbacks, and what breaks without `update-source`?
4. What is the difference between a peer-group and dynamic neighbors?
5. What is the limitation of `bgp listen range`?
6. Why does the `network` command require an exact match with the routing table?
7. What happens to a session when you add `route-reflector-client` to a running neighbor?
8. How would you add redundancy to a Route Reflector design?

---

## Repository Structure (suggested)

```
bgp-route-reflector-lab/
├── README.md
├── images/
│   └── topology.png
└── configs/            # add the running-config of each router here
    ├── R1.txt
    ├── ...
    └── R10.txt
```
