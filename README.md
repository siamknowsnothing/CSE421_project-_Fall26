# Island Marine Observatory Network (IMON)

A complete enterprise network designed and built in **Cisco Packet Tracer** for the CSE421 (Computer Networks) lab at BRAC University.

The network connects six units of an island marine observatory. Each unit has its own LAN behind a router, the routers are joined by serial links, and the whole design runs on a single /16 split with VLSM. It uses RIPv2 together with five types of static routes, server-based and router-based DHCP, DHCP relay, central DNS, a web server and email between two domains.

![Labeled topology](screenshots/topology.png)

---

## Units

| Unit | Name | Hosts | Network |
| --- | --- | --- | --- |
| HCC | Harbor Control Center (central, hosts the main servers) | 400 | 18.119.0.0/23 |
| BDU | Buoy Data Unit | 250 | 18.119.2.0/24 |
| WMU | Weather Modeling Unit (second mail and DHCP server) | 180 | 18.119.3.0/24 |
| SLU | Satellite Link Unit (has a backup link to WMU) | 120 | 18.119.4.0/25 |
| RVD | Research Vessel Dock | 60 | 18.119.4.128/26 |
| RLS | Remote Lighthouse Station | 28 | 18.119.4.192/27 |

### Topology

```
        SLU ─── HCC ─── BDU
          \              |
  (backup) \             |
            \────────── WMU
                         |
                        RVD
                         |
                        RLS
```

---

## Addressing

The base network **18.119.0.0/16** comes from the group's student IDs:

- First octet = last two digits of Member 2's ID → **18**
- Second octet = last two digits of Member 1's ID + 100 → **119**

Subnets were allocated largest first (VLSM). The six router-to-router links each use a /30:

| Link | Subnet |
| --- | --- |
| HCC – BDU | 18.119.4.224/30 |
| HCC – SLU | 18.119.4.228/30 |
| BDU – WMU | 18.119.4.232/30 |
| WMU – RVD | 18.119.4.236/30 |
| RVD – RLS | 18.119.4.240/30 |
| SLU – WMU (backup) | 18.119.4.244/30 |

In every LAN the router takes the first usable address, followed by servers and printers (static). PCs get their addresses from DHCP.

---

## Routing

### Dynamic: RIPv2
- Runs on HCC, BDU, SLU, WMU and RVD with `no auto-summary`.
- RLS does not run any routing protocol.
- The SLU–WMU backup link is passive, so it is not advertised in RIP.
- RVD and HCC redistribute their static routes to the RLS LAN into RIP.

### Static routes

| Type | Router | Route |
| --- | --- | --- |
| Next-hop | HCC | `ip route 18.119.4.192 255.255.255.224 18.119.4.226` |
| Exit-interface | RVD | `ip route 18.119.4.192 255.255.255.224 Serial0/0/1` |
| Recursive | BDU | `ip route 18.119.4.192 255.255.255.224 18.119.4.238` |
| Default | RLS | `ip route 0.0.0.0 0.0.0.0 18.119.4.241` |
| Floating (AD 150) | SLU | `ip route 18.119.0.0 255.255.254.0 18.119.4.246 150` |

When SLU's primary link to HCC goes down, the floating route through WMU takes over automatically.

---

## Services

| Service | Location | Address |
| --- | --- | --- |
| DNS | HCC | 18.119.0.2 |
| Web (`www.island-observatory.marine`) | HCC | 18.119.0.3 |
| Mail (harbor domain) | HCC | 18.119.0.4 |
| DHCP (HCC + BDU via relay) | HCC | 18.119.0.5 |
| Mail (weather domain) | WMU | 18.119.3.2 |
| DHCP (WMU + RLS via relay) | WMU | 18.119.3.3 |

SLU and RVD use router-based DHCP. BDU and RLS use DHCP relay (`ip helper-address`).

> Packet Tracer rejects email addresses ending in `.marine`, so the mailboxes use `@mail.harbor.com` and `@mail.weather.com`. The mail servers keep their `.marine` names in DNS.

---

## Verified

- End-to-end ping between all units
- Website reachable by domain name from every network
- Email between users in the same domain and across both domains
- Floating route activates when the primary SLU–HCC link is shut down, and RIP takes back over once it is restored

---

## Repository contents

| File | Description |
| --- | --- |
| `IMON.pkt` | Packet Tracer project file |
| `IMON_Report.pdf` | Full report: VLSM tree, addressing table, router configs, explanations, test results |
| `screenshots/` | Topology, routing tables, server and test screenshots |

## How to open

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) (built with version 9.x).
2. Open `IMON.pkt`.
3. Wait a few seconds (or press Fast Forward Time) for links to come up and RIP to converge.

---

## Team

| Member | Role |
| --- | --- |
| [Member 1 name] | Routing verification, failover test, topology labels |
| **Tariqul Siam** | VLSM design, topology build, all router configurations, servers, DHCP, testing |
| [Member 3 name] | Screenshots, report write-up |

BRAC University · CSE421 Computer Networks Lab · December 2026
