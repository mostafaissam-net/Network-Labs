# Network Labs

Hands-on networking labs for **CCNA / CCNP / CCIE / Service Provider** study. Each lab includes the topology, configurations, verification and a short write-up that explains *why* each step is done.

All labs are built and tested in **GNS3**.

---

## Labs

### BGP

| # | Lab | What it covers |
|---|---|---|
| 01 | [BGP Route Reflector](BGP-Labs/01-route-reflector/README.md) | iBGP full-mesh problem, Route Reflectors, peer-groups, dynamic neighbors, RR redundancy |
| 02 | [BGP Private AS, Local AS & BFD](BGP-Labs/02-private-as-local-as-bfd/README.md) | `remove-private-as` (`all`, `replace-as`), `local-as` for AS migrations, BFD fast failure detection |
| 03 | [BGP Route Filtering](BGP-Labs/03-route-filter-acl-prefix-list/README.md) | Route filtering with ACL and prefix-list, soft-reconfiguration inbound |

---

## Repository Structure

```
Network-Labs/
└── BGP-Labs/
    ├── 01-route-reflector/
    │   ├── README.md
    │   └── images/
    ├── 02-private-as-local-as-bfd/
    │   ├── README.md
    │   └── images/
    └── 03-route-filter-acl-prefix-list/
        ├── README.md
        └── images/
    
```

Each lab folder contains its own `README.md` with the topology, configuration, verification steps, troubleshooting notes and interview questions.

---

## Credits

The BGP labs follow the *BGP BootCamp* series by Mohamed Elhady (CCNA-CCNP-CCIE Labs). The write-ups and notes are my own practice and documentation.
