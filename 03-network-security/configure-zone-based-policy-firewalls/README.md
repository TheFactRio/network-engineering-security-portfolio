# Configure Zone-Based Policy Firewalls

## 📌Overview

This lab demonstrates how to turn a Cisco IOS router into a stateful firewall with a Zone-Based Policy Firewall (ZPF). R1 and R3 are stub sites connected through R2, which simulates an ISP. ZPF is configured on R3 only, which has three interfaces with three different trust levels: an internal network, a conference room network and the Internet.

The lab is based on a Cisco NetAcad ZPF exercise and was adapted to GNS3 (2.2.61):

- Routers: Cisco IOSv (IOS 15.9)
- Switches: Cisco IOSvL2 (IOS 15.2), default configuration, no VLANs
- PCs: VPCS

## 🎯Objectives

- Configure host names, interface addressing, static routes and basic device security on three routers
- Verify end-to-end connectivity before any firewall policy is applied
- Create the security zones INSIDE, CONFROOM and INTERNET on R3
- Create inspect class-maps and policy-maps for the allowed traffic
- Create zone-pairs, attach the policies and assign interfaces to zones
- Verify that Internet-originated traffic is blocked, internal traffic is inspected with automatic return handling, and conference room traffic is restricted
- Understand the behavior of the self zone and block Internet traffic to the router itself

## Topology

![Topology](topology.png)

The security policy enforced by R3:

| Source zone | Destination zone | Policy |
|---|---|---|
| INSIDE | INTERNET | Inspect TCP, UDP and ICMP (return traffic allowed automatically) |
| CONFROOM | INTERNET | Inspect HTTP, HTTPS and DNS only |
| INTERNET | INSIDE / CONFROOM | No zone-pair, traffic is dropped |
| INSIDE | CONFROOM | No zone-pair, traffic is dropped |
| CONFROOM | INSIDE | No zone-pair, traffic is dropped |
| INTERNET | self | Drop (Challenge) |
| INSIDE / CONFROOM | self | Allowed (default behavior of the self zone) |

## 📋Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway | Connected To / Zone |
|---|---|---|---|---|---|
| R1 | G0/0 | 10.1.1.1 | 255.255.255.252 | - | R2 G0/0 |
| R1 | G0/1 | 192.168.1.1 | 255.255.255.0 | - | R1 LAN (Switch-2) |
| R2 | G0/0 | 10.1.1.2 | 255.255.255.252 | - | R1 G0/0 |
| R2 | G0/1 | 10.2.2.2 | 255.255.255.252 | - | R3 G0/1 |
| R3 | G0/0 | 192.168.33.1 | 255.255.255.0 | - | Conference room LAN, zone CONFROOM |
| R3 | G0/1 | 10.2.2.1 | 255.255.255.252 | - | R2 G0/1, zone INTERNET |
| R3 | G0/2 | 192.168.3.1 | 255.255.255.0 | - | Internal LAN (Switch-1), zone INSIDE |
| PC-1 (VPCS) | eth0 | 192.168.1.3 | 255.255.255.0 | 192.168.1.1 | R1 LAN |
| PC-2 (VPCS) | eth0 | 192.168.3.3 | 255.255.255.0 | 192.168.3.1 | R3 internal LAN |
| PC-3 (VPCS) | eth0 | 192.168.33.3 | 255.255.255.0 | 192.168.33.1 | R3 conference room LAN |

## ⚙️Configuration Summary

The full command history is in [commands-used.txt](./configs/commands-used.txt). Final running configurations are in the `configs` folder.

### R1 and R3 (stub routers)

- Hostname, interface addressing, `no ip domain-lookup`
- Default route to R2 (`ip route 0.0.0.0 0.0.0.0 10.1.1.2` on R1, `10.2.2.2` on R3)

### R2 (ISP)

- Hostname, interface addressing, `no ip domain-lookup`
- Static routes to the three remote networks: 192.168.1.0/24 via R1, 192.168.3.0/24 and 192.168.33.0/24 via R3

### Basic security (R1, R2, R3)

- `security passwords min-length 10`
- Domain name `ccnasecurity.com` and 1024-bit RSA keys
- Local user `admin01` and `enable secret`, both type 9 (scrypt)
- `login local` on console, aux and vty, `exec-timeout 5 0`, `logging synchronous` on console
- `transport input ssh` on vty lines

### R3 zone-based policy firewall

Zones and interface membership:

```
zone security INSIDE
zone security CONFROOM
zone security INTERNET

interface GigabitEthernet0/0
 zone-member security CONFROOM
interface GigabitEthernet0/1
 zone-member security INTERNET
interface GigabitEthernet0/2
 zone-member security INSIDE
```

Class-maps and policy-maps:

```
class-map type inspect match-any INSIDE_PROTOCOLS
 match protocol tcp
 match protocol udp
 match protocol icmp
class-map type inspect match-any CONFROOM_PROTOCOLS
 match protocol http
 match protocol https
 match protocol dns

policy-map type inspect INSIDE_TO_INTERNET
 class type inspect INSIDE_PROTOCOLS
  inspect
policy-map type inspect CONFROOM_TO_INTERNET
 class type inspect CONFROOM_PROTOCOLS
  inspect
policy-map type inspect INTERNET_TO_SELF
 class class-default
  drop
policy-map type inspect INSIDE
 class class-default
  pass
```

Zone-pairs:

```
zone-pair security INSIDE_TO_INTERNET source INSIDE destination INTERNET
 service-policy type inspect INSIDE_TO_INTERNET
zone-pair security CONFROOM_TO_INTERNET source CONFROOM destination INTERNET
 service-policy type inspect CONFROOM_TO_INTERNET
zone-pair security INTERNET_TO_SELF source INTERNET destination self
 service-policy type inspect INTERNET_TO_SELF
zone-pair security INSIDE source INSIDE destination INSIDE
 service-policy type inspect INSIDE
```

All passwords in this repository are lab-only credentials.

## ✅Verification

### Basic connectivity before ZPF

Interfaces are up with the addressing from the table, and each router has the expected routes. R1 and R3 use a default route, R2 has static routes to all three remote networks:

![R1 interfaces and routes](screenshots/01-r1-interfaces-routes.png)
![R2 interfaces and routes](screenshots/02-r2-interfaces-routes.png)
![R3 interfaces and routes](screenshots/03-r3-interfaces-routes.png)

R1 reaches R3 on the R2-R3 link, and on both R3 LAN-side interfaces:

![R1 ping R3 Internet link](screenshots/04-r1-ping-r3-internet-link.png)
![R1 ping R3 LAN interfaces](screenshots/05-r1-ping-r3-lan-interfaces.png)

End-to-end reachability from PC-1 to the internal PC-2 and the conference room PC-3, before any firewall policy exists:

![PC-1 ping PC-2 before ZPF](screenshots/06-pc1-ping-pc2-before-zpf.png)
![PC-1 ping PC-3 before ZPF](screenshots/07-pc1-ping-pc3-before-zpf.png)

At this point R3 has no zones, class-maps or policy-maps, so nothing restricts the traffic.

### ZPF configuration on R3

Zones, class-maps, policy-maps and zone-pairs in the running configuration:

![R3 ZPF running configuration](screenshots/08-r3-zpf-running-config.png)

All four zone-pairs have their service policy attached:

![R3 show zone-pair security](screenshots/09-r3-show-zone-pair.png)

Each zone contains the correct interface. The `self` zone is system defined:

![R3 show zone security](screenshots/10-r3-show-zone-security.png)

### Traffic originating on the Internet

PC-1 sits behind R1 and R2, so R3 sees its packets arriving on G0/1 (INTERNET). Pings to PC-2 (INSIDE) and PC-3 (CONFROOM) time out. There is no INTERNET to INSIDE or INTERNET to CONFROOM zone-pair, so the traffic is dropped:

![PC-1 ping PC-2 and PC-3 blocked](screenshots/11-pc1-ping-pc2-pc3-blocked.png)

### Traffic originating on the internal network

PC-2 pings PC-1 successfully. The INSIDE to INTERNET policy inspects ICMP, so R3 creates a temporary entry that lets the echo reply back in:

![PC-2 ping PC-1 allowed](screenshots/12-pc2-ping-pc1-allowed.png)

### Traffic originating in the conference room

PC-3 cannot ping PC-1, because the CONFROOM to INTERNET policy inspects only HTTP, HTTPS and DNS. ICMP falls into `class-default` and is dropped:

![PC-3 ping PC-1 blocked](screenshots/13-pc3-ping-pc1-blocked.png)

### Isolation between INSIDE and CONFROOM

No zone-pair exists between the two zones in either direction, so internal and conference room hosts cannot reach each other:

![PC-2 ping PC-3 blocked](screenshots/14-pc2-ping-pc3-blocked.png)
![PC-3 ping PC-2 blocked](screenshots/15-pc3-ping-pc2-blocked.png)

### Inspection counters

`show policy-map type inspect zone-pair` after the tests shows what each policy did with the traffic.

INSIDE_TO_INTERNET matched ICMP and created two inspected sessions (the pings from PC-2). Its `class-default` drop counter is 0. The CONFROOM_PROTOCOLS counters (HTTP, HTTPS, DNS) are 0, because no such traffic was generated:

![R3 policy-map counters, INSIDE and CONFROOM](screenshots/16a-r3-policy-map-inside-confroom.png)

The CONFROOM_TO_INTERNET `class-default` dropped 33 packets, which are the ICMP pings from PC-3. The INTERNET_TO_SELF policy dropped 20 packets, which are the pings from PC-1 to R3. The INSIDE to INSIDE `pass` policy has 0 packets, because the INSIDE zone has only one interface:

![R3 policy-map counters, CONFROOM and self zone](screenshots/16b-r3-policy-map-confroom-self.png)

HTTP, HTTPS and DNS from the conference room could not be generated with VPCS. That part of the policy is verified by the configuration and by the fact that ICMP from the same zone is dropped.

### Self zone

All R3 IP addresses belong to the `self` zone. Without a policy for it, traffic to the router itself is allowed regardless of the source zone. PC-1 (Internet side) and PC-3 (conference room) can both ping R3's internal interface 192.168.3.1, even though they cannot reach hosts in INSIDE:

![PC-1 ping R3 inside interface](screenshots/17-pc1-ping-r3-inside-ip-self-zone.png)
![PC-3 ping R3 inside interface](screenshots/18-pc3-ping-r3-inside-ip-self-zone.png)

After the `INTERNET_TO_SELF` policy (Challenge) the same ping from PC-1 is dropped. Traffic from the conference room to the self zone is still allowed (screenshot 18):

![PC-1 ping R3 inside interface after INTERNET_TO_SELF](screenshots/19-pc1-ping-r3-inside-ip-blocked-after-internet-to-self.png)

## 🛠️Troubleshooting Notes

### Zone-pair direction

Zone-pairs are unidirectional. `INSIDE_TO_INTERNET` lets internal hosts start traffic, and return traffic is handled by `inspect`. No `INTERNET_TO_INSIDE` pair is needed, and none is created, which is why Internet-originated traffic is dropped.

### Self zone is not blocked by default

Before the Challenge, hosts on the Internet side could still ping and reach any R3 address. With `INTERNET_TO_SELF` all Internet traffic to R3 is dropped, including management traffic and routing protocols. R3 here uses static routing only, so nothing breaks, but on a real edge router a more selective class-map would be needed (for example, to allow SSH from a management host).

## 🧠Lessons Learned

- ZPF is deny-by-default between zones. Traffic between two zones passes only if a zone-pair with a policy exists for that direction.
- `inspect` creates return-traffic entries dynamically. `pass` does not, and `drop` blocks outright.
- Interfaces in a zone with no zone-pair to another zone cannot talk to it at all. That is how INSIDE and CONFROOM stay isolated without any explicit rule.
- The `self` zone has a permissive default. Protecting the router control plane needs its own zone-pairs.
- Class-maps select traffic and policy-maps decide its fate. Keeping them separate makes policies easy to reuse.
- Limiting a guest network to HTTP, HTTPS and DNS is a much tighter policy than a classic ACL that permits everything outbound.
- The INSIDE to INSIDE `pass` policy from the Appendix is only needed on IOS versions that block traffic between two interfaces in the same zone. R3 has a single interface in INSIDE, so it has no practical effect here.

## 📁Files

| File | Description |
|---|---|
| [topology.png](./topology.png) | Network topology with zones |
| [configure-zone-based-policy-firewalls.gns3](./gns3/configure-zone-based-policy-firewalls.gns3) | GNS3 project file |
| [r1-config.txt](./configs/r1-config.txt) | Final R1 running configuration |
| [r2-config.txt](./configs/r2-config.txt) | Final R2 running configuration |
| [r3-config.txt](./configs/r3-config.txt) | Final R3 running configuration with ZPF |
| [commands-used.txt](./configs/commands-used.txt) | Commands entered on all devices, in order |
| [screenshots/](./screenshots/) | Verification screenshots |
