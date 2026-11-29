# Site-to-Site IPsec VPN

## 📌Overview

This lab builds an IPsec site-to-site VPN between two Cisco routers (R1 and R3) across an untrusted transit router (R2). Traffic between the 192.168.1.0/24 and 192.168.3.0/24 LANs is encrypted with ESP in tunnel mode, while all other traffic, such as OSPF and pings sourced from the transit link addresses, stays unencrypted.

The lab is based on a Cisco NetAcad exercise, "Configure a Site-to-Site VPN Using Cisco IOS", and was adapted to GNS3 (2.2.61):

- Routers: Cisco IOSv (IOS 15.9)
- Switches: Cisco IOSvL2 (IOS 15.2), default configuration, no VLANs
- PCs: VPCS

R2 plays the role of the ISP. It only forwards packets, has no knowledge of the VPN and no crypto configuration, so it cannot read the protected traffic. Routing between the sites is done with OSPF (process 101, area 0), as in the original lab.

## 🎯Objectives

- Configure hostnames, interface IP addresses and access passwords (scrypt enable secret, local user, SSH)
- Configure the OSPF dynamic routing protocol
- Configure IPsec VPN settings on R1 and R3:
  - IKE Phase 1: ISAKMP policy with AES-256, pre-shared key, DH group 14, SHA
  - IPsec Phase 2: transform set, interesting traffic ACL and crypto map with PFS
- Verify the site-to-site IPsec VPN configuration
- Test the IPsec VPN operation: uninteresting traffic must not bring up the tunnel, interesting traffic must bring it up and be encrypted

## Topology

![Topology](topology.png)

## 📋Addressing Table

| Device | Interface | IP Address | Subnet Mask | Connected To / Purpose |
|---|---|---|---|---|
| R1 | G0/0 | 10.1.1.1 | 255.255.255.252 | R2 G0/0, VPN endpoint (crypto map) |
| R1 | G0/1 | 192.168.1.1 | 255.255.255.0 | R1 LAN (Switch-1 G0/0) |
| R2 | G0/0 | 10.1.1.2 | 255.255.255.252 | R1 G0/0 |
| R2 | G0/1 | 10.2.2.2 | 255.255.255.252 | R3 G0/0 |
| R3 | G0/0 | 10.2.2.1 | 255.255.255.252 | R2 G0/1, VPN endpoint (crypto map) |
| R3 | G0/1 | 192.168.3.1 | 255.255.255.0 | R3 LAN (Switch-2 G0/0) |
| PC1 (VPCS) | e0 | 192.168.1.3 | 255.255.255.0 | Switch-1 G0/1, gateway 192.168.1.1 |
| PC2 (VPCS) | e0 | 192.168.3.3 | 255.255.255.0 | Switch-2 G0/1, gateway 192.168.3.1 |

IPsec parameters:

| Parameter | Value |
|---|---|
| IKE version | IKEv1, ISAKMP policy 10 |
| IKE encryption / hash | AES-256 / SHA-1 |
| IKE authentication | Pre-shared key (`cisco123`) |
| IKE DH group / lifetime | Group 14 / 3600 s |
| Transform set | `50`: `esp-aes 256 esp-sha-hmac`, tunnel mode |
| PFS | Group 14 |
| IPsec SA lifetime | 900 s (crypto map), overrides the global 1800 s |
| Interesting traffic | ACL 101: 192.168.1.0/24 <-> 192.168.3.0/24 |

## ⚙️Configuration Summary

### R1

- Hostname, interface addressing and OSPF 101 for 10.1.1.0/30 and 192.168.1.0/24
- Basic security: `security passwords min-length 10`, type 9 (scrypt) enable secret, local user `admin01`, SSH version 2 only on the vty lines, `exec-timeout 5 0`
- ISAKMP policy 10 and pre-shared key for peer 10.2.2.1
- Transform set `50`, ACL 101 (`192.168.1.0/24` to `192.168.3.0/24`)
- Crypto map `CMAP 10` (peer 10.2.2.1, PFS group 14, SA lifetime 900 s) applied to G0/0

### R2 (ISP)

- Interface addressing and OSPF 101 for both transit links
- Same basic security as R1
- No crypto configuration

### R3

- Hostname, interface addressing and OSPF 101 for 10.2.2.0/30 and 192.168.3.0/24
- Same basic security as R1
- ISAKMP policy 10 and pre-shared key for peer 10.1.1.1
- Transform set `50`, ACL 101 (`192.168.3.0/24` to `192.168.1.0/24`, the mirror of R1)
- Crypto map `CMAP 10` (peer 10.1.1.1, PFS group 14, SA lifetime 900 s) applied to G0/0

### PCs and switches

- PC1: `ip 192.168.1.3/24 192.168.1.1`
- PC2: `ip 192.168.3.3/24 192.168.3.1`
- Switch-1 and Switch-2 are left at their default configuration (all ports in VLAN 1)

## ✅Verification

### Basic connectivity (before the VPN)

All router interfaces are up with the addresses from the table:

![R1 interfaces](screenshots/01-r1-interfaces.png)
![R2 interfaces and OSPF neighbors](screenshots/02-r2-interfaces-ospf.png)
![R3 interfaces](screenshots/03-r3-interfaces.png)

R2 has OSPF adjacencies with R1 and R3, and R1 learns the remote LAN 192.168.3.0/24 through R2:

![R1 OSPF routes](screenshots/04-r1-ospf-routes.png)

Both PCs have the addresses and gateways from the table:

![PC1 and PC2 IP settings](screenshots/05-pc1-pc2-ip.png)

PC1 reaches PC2 in clear text over the R1 - R2 - R3 path. The TTL is 61, which means three routers were crossed:

![PC1 ping PC2 before VPN](screenshots/06-pc1-ping-pc2-before-vpn.png)

R1 reaches the R3 LAN interface:

![R1 ping R3 before VPN](screenshots/07-r1-ping-r3-before-vpn.png)

### Basic device security

Minimum password length of 10, type 9 (scrypt) enable secret and local user `admin01`, domain name `ccnasecurity.com`, and SSH enabled as version 2.0 with the RSA host key `R1.ccnasecurity.com` on R1:

![R1 basic security](screenshots/08-r1-basic-security.png)

### IPsec policy on R1 and R3

The ISAKMP policy on both routers is identical: AES-256, pre-share, DH group 14, SHA, lifetime 3600 s:

![R1 ISAKMP policy](screenshots/09-r1-isakmp-policy.png)
![R3 ISAKMP policy](screenshots/10-r3-isakmp-policy.png)

Transform set `50` uses ESP with AES-256 and SHA-HMAC in tunnel mode on both routers. The transform set `default` is built into IOS and is not used:

![R1 transform set](screenshots/11-r1-transform-set.png)
![R3 transform set](screenshots/12-r3-transform-set.png)

The crypto map points to the correct peer, matches ACL 101, uses PFS group 14 and is applied to G0/0:

![R1 crypto map](screenshots/13-r1-crypto-map.png)
![R3 crypto map after troubleshooting](screenshots/14-r3-crypto-map-after-troubleshooting.png)

### Tunnel state before testing

Before any traffic is sent, the ISAKMP SA table is empty and the IPsec SA counters are all zero. The tunnel is not up until interesting traffic appears:

![R1 tunnel idle](screenshots/15-r1-tunnel-idle-before-testing.png)

### Uninteresting traffic does not start the tunnel

OSPF hellos (multicast 224.0.0.5) cross the R1 - R2 link in clear text and do not match ACL 101. The ISAKMP SA table stays empty:

![R1 OSPF uninteresting traffic](screenshots/16-r1-ospf-uninteresting-traffic.png)

A plain `ping 192.168.3.1` from R1 uses 10.1.1.1 (the outgoing interface) as the source address. It does not match ACL 101, so it is sent unencrypted and no ISAKMP SA is created. The same applies to a ping to the peer address 10.2.2.1:

![R1 ping R3 uninteresting traffic](screenshots/17-r1-ping-r3-uninteresting-traffic.png)

### Interesting traffic brings up the tunnel

An extended ping from R1 with source 192.168.1.1 matches ACL 101. The first packet is lost while IKE negotiates the tunnel (80 percent success), and the ISAKMP SA to 10.2.2.1 is in the `QM_IDLE` state, which means it is established:

![R1 ping R3 interesting traffic](screenshots/18-r1-ping-r3-interesting-traffic.png)

PC1 pings PC2 through the tunnel. The TTL is now 62 instead of 61. The ESP packet is routed through R2 with its own outer TTL, so R2 does not decrement the inner TTL and the tunnel hides that hop:

![PC1 ping PC2 through the tunnel](screenshots/19-pc1-ping-pc2-through-tunnel.png)

The IPsec SA on R1 shows 9 packets encapsulated, encrypted, decapsulated and verified (4 replies from the R1 ping plus 5 from the PC1 ping). Both directions use `esp-256-aes esp-sha-hmac` in tunnel mode with PFS group 14:

![R1 IPsec SA after testing](screenshots/20-r1-ipsec-sa-after-testing.png)

`show crypto session` on R1 shows the session as `UP-ACTIVE` with both IKE and IPsec flows:

![R1 crypto session](screenshots/21-r1-crypto-session.png)

R3 sees the same tunnel from the other side. The ISAKMP SA between 10.1.1.1 (R1, the initiator) and 10.2.2.1 is `QM_IDLE` and `ACTIVE`. For the protected flow with the remote network 192.168.1.0/24, the IPsec SA counters show 4 packets encapsulated and encrypted and 4 packets decapsulated and verified. The counters were taken after the SAs had been cleared for the capture below, so they are lower than the R1 counters above:

![R3 ISAKMP and IPsec SA](screenshots/22-r3-isakmp-ipsec-sa.png)

### Packet capture on the R1 - R2 link

A Wireshark capture on the link between R1 and R2 was started after clearing the SAs (`clear crypto isakmp` and `clear crypto sa`), then PC1 pinged PC2. With the filter `isakmp`, the following is visible between 10.1.1.1 and 10.2.2.1:

- Two Informational messages exchanged when the existing SAs were cleared
- IKE Phase 1: six `Identity Protection (Main Mode)` messages, started by R1
- IKE Phase 2: three `Quick Mode` messages, which create the IPsec SAs

The tunnel is built on demand, only after the SAs were cleared and new interesting traffic arrived:

![Wireshark IKE negotiation](screenshots/23-wireshark-isakmp.png)

With the filter `icmp || esp`, the ping from PC1 to PC2 appears only as ESP packets between the tunnel endpoints 10.1.1.1 and 10.2.2.1. There are two SPIs, one for each direction (`0x3aec42dc` from R1 to R3 and `0xf6d8ddee` from R3 to R1), and each request or reply is a 166-byte ESP packet. No ICMP packets between 192.168.1.3 and 192.168.3.3 are visible, so the inner addresses and payload are hidden.

The ping from R1 to 192.168.3.1 with the default source address 10.1.1.1 (uninteresting traffic) appears as readable ICMP echo requests and replies on the same link, with the real addresses and TTL values:

![Wireshark ESP compared with clear ICMP](screenshots/24-wireshark-esp-vs-icmp.png)

## 🛠️Troubleshooting Notes

### Incomplete crypto map on R3

After the crypto map was applied on both routers, an extended ping from R1 (source 192.168.1.1) to 192.168.3.1 failed with 0 percent success.

![R1 ping R3 failed](screenshots/26-r1-ping-r3-fail.png)

`show crypto map` on R3 explained the failure. The map was in an incomplete state with two errors:

- `match address 101` was missing, so R3 had no interesting traffic definition (`No matching address list set`)
- `set peer` pointed to 10.1.1.2, the address of R2, instead of the R1 endpoint 10.1.1.1

![R3 crypto map before troubleshooting](screenshots/25-r3-crypto-map-before-troubleshooting.png)

Fix on R3:

```
crypto map CMAP 10 ipsec-isakmp
 match address 101
 set peer 10.1.1.1
```

After the fix the tunnel came up (see the interesting traffic test and the R3 crypto map screenshot above). While the map was broken, the traffic matching ACL 101 was dropped, not sent in clear text.

### Testing with the wrong source address

A plain `ping 192.168.3.1` on R1 never brought up the tunnel, because the source address was 10.1.1.1 and ACL 101 only matches 192.168.1.0/24 to 192.168.3.0/24. The test must be run from a LAN host or with `ping 192.168.3.1 source 192.168.1.1`.

### First packet lost

The first echo is lost when the tunnel is not yet established, because the router has to complete IKE Phase 1 and Phase 2 before it can encrypt. This is expected and the following packets pass.

### OSPF router ID and mask typos

`router ospf 101` was entered before any interface had an IP address, and R2 logged `%OSPF-4-NORTRID` (failed to allocate a router ID). The process started after the interfaces were addressed. Some transit interfaces were first configured with /24 masks and were corrected to /30.

## 🧠Lessons Learned

- Only traffic that matches the crypto ACL is protected. Everything else, including routing protocol hellos, is forwarded in clear text.
- The ACLs on both peers must be mirror images, and the ISAKMP policy, pre-shared key and transform set must match exactly.
- The tunnel is built on demand. An empty ISAKMP SA table before testing is normal, and the first packet is lost during negotiation.
- Pings from a router use the outgoing interface as the source by default, so VPN tests on a router need an extended ping with the LAN address as source.
- `show crypto map` is the fastest way to find an incomplete configuration, because it reports a missing peer or access list directly.
- `show crypto ipsec sa` counters (encaps, decaps, encrypt, decrypt) prove that packets really pass through the tunnel. The Wireshark capture confirms that only ESP is visible on the transit link.
- The VPN protects traffic only between the two tunnel endpoints. Traffic between PC1 and its gateway R1 (and between PC2 and R3) travels in clear text inside each LAN, so a sniffer on the LAN would see it.
- The transit router R2 needs no crypto configuration. It only has to route between the tunnel endpoints.

## 📁Files

| File | Description |
|---|---|
| [topology.png](./topology.png) | Network topology |
| [site-to-site-ipsec-vpn.gns3](./gns3/site-to-site-ipsec-vpn.gns3) | GNS3 project file |
| [r1-config.txt](./configs/r1-config.txt) | Final R1 running configuration |
| [r2-config.txt](./configs/r2-config.txt) | Final R2 running configuration |
| [r3-config.txt](./configs/r3-config.txt) | Final R3 running configuration |
| [ipsec-vpn-commands.txt](./configs/ipsec-vpn-commands.txt) | Clean command sequence for the VPN configuration |
| [pc-config.txt](./configs/pc-config.txt) | VPCS commands for PC1 and PC2 |
| [screenshots/](./screenshots/) | Verification screenshots |
