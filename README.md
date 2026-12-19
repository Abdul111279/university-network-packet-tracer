# University Network Project (Cisco Packet Tracer)

A complete university network built in Cisco Packet Tracer. It has 3 departments and 1 Administration block, each on its own VLAN. The network uses a router for inter-VLAN routing, a DHCP server, a DNS and web server, basic device security, and internet access through NAT.

This README explains every step, with the commands, so you can understand and rebuild the project from scratch.

## Table of contents

1. [Project overview](#project-overview)
2. [Topology](#topology)
3. [Devices](#devices)
4. [Addressing plan](#addressing-plan)
5. [Cabling](#cabling)
6. [Step 1: VLANs and trunks](#step-1-vlans-and-trunks)
7. [Step 2: Router and inter-VLAN routing](#step-2-router-and-inter-vlan-routing)
8. [Step 3: Static IPs and ping tests](#step-3-static-ips-and-ping-tests)
9. [Step 4: DHCP](#step-4-dhcp)
10. [Step 5: Web server and DNS](#step-5-web-server-and-dns)
11. [Step 6: Security](#step-6-security)
12. [Step 7: ISP, NAT and internet access](#step-7-isp-nat-and-internet-access)
13. [Step 8: Final testing](#step-8-final-testing)
14. [Common mistakes and fixes](#common-mistakes-and-fixes)
15. [Glossary](#glossary)
16. [Possible improvements](#possible-improvements)

## Project overview

| Item | Details |
| --- | --- |
| Tool | Cisco Packet Tracer |
| Departments | DEPT1, DEPT2, DEPT3 and Administration |
| Each department | 4 PCs and 1 printer |
| Administration | 4 PCs, 1 printer and 1 server |
| Routing | Router-on-a-stick (inter-VLAN routing) |
| Services | DHCP, DNS, web server |
| Security | Passwords and shutdown of unused ports |
| Internet | ISP router, default route and NAT (PAT) |

What you learn from this project:

- How to split one switch into several networks with VLANs.
- How trunk ports carry many VLANs on one cable.
- How a router connects different VLANs.
- How DHCP gives IP addresses automatically.
- How DNS and a web server work together.
- How NAT lets private IPs reach the internet.

## Topology

```mermaid
graph TD
    PUB["PUBLIC-SRV<br/>8.8.8.8"] --- ISP["ISP router<br/>200.1.1.2"]
    ISP --- R1["R1<br/>Gateway + NAT"]
    R1 --- CORE["CORE-SW<br/>trunks to all"]
    CORE --- S1["SW-DEPT1<br/>VLAN 10"]
    CORE --- S2["SW-DEPT2<br/>VLAN 20"]
    CORE --- S3["SW-DEPT3<br/>VLAN 30"]
    CORE --- S4["SW-ADMIN<br/>VLAN 40"]
    S1 --- D1["4 PCs + 1 printer"]
    S2 --- D2["4 PCs + 1 printer"]
    S3 --- D3["4 PCs + 1 printer"]
    S4 --- D4["4 PCs + 1 printer + 1 server"]
```

R1 connects to CORE-SW. CORE-SW connects to the four department switches with trunk links. R1 also connects to an ISP router, and the ISP router connects to a public server that represents the internet.

## Devices

| Device | Model | Count | Names |
| --- | --- | --- | --- |
| Router | 2911 | 2 | R1 (university), ISP (internet) |
| Switch | 2960-24TT | 5 | CORE-SW, SW-DEPT1, SW-DEPT2, SW-DEPT3, SW-ADMIN |
| PC | PC-PT | 16 | 4 in each department |
| Printer | Printer-PT | 4 | 1 in each department |
| Server | Server-PT | 2 | Administration server, PUBLIC-SRV |

## Addressing plan

Each department has its own VLAN and its own subnet. The rule is: 1 VLAN = 1 subnet.

| Department | Switch | VLAN | Network | Gateway |
| --- | --- | --- | --- | --- |
| DEPT1 | SW-DEPT1 | 10 | 192.168.10.0/24 | 192.168.10.1 |
| DEPT2 | SW-DEPT2 | 20 | 192.168.20.0/24 | 192.168.20.1 |
| DEPT3 | SW-DEPT3 | 30 | 192.168.30.0/24 | 192.168.30.1 |
| Administration | SW-ADMIN | 40 | 192.168.40.0/24 | 192.168.40.1 |

The last number of an IP address shows the device type:

| Device | Last number | Example | Type |
| --- | --- | --- | --- |
| Gateway (router) | .1 | 192.168.10.1 | Static |
| Server | .10 | 192.168.40.10 (Administration only) | Static |
| Printer | .15 | 192.168.10.15 | Static |
| PCs | .100 and up | 192.168.10.100 | DHCP |

PCs were first tested with static IPs (`.11` to `.14`) and later moved to DHCP. The DHCP range starts at `.100` so it never clashes with the static addresses of the printer and server.

Internet links:

| Link | Device | Port | IP | Mask |
| --- | --- | --- | --- | --- |
| R1 to ISP | R1 | Gig0/1 | 200.1.1.1 | 255.255.255.252 |
| R1 to ISP | ISP | Gig0/0 | 200.1.1.2 | 255.255.255.252 |
| ISP to PUBLIC-SRV | ISP | Gig0/1 | 8.8.8.1 | 255.255.255.0 |
| ISP to PUBLIC-SRV | PUBLIC-SRV | FastEthernet0 | 8.8.8.8 | 255.255.255.0 |

## Cabling

Use a copper straight-through cable for PC, printer and server to a switch. Use a copper cross-over cable for switch to switch and router to router.

| From | Port | To | Port |
| --- | --- | --- | --- |
| R1 | Gig0/0 | CORE-SW | Fa0/1 |
| CORE-SW | Fa0/21 | SW-DEPT1 | Fa0/24 |
| CORE-SW | Fa0/22 | SW-DEPT2 | Fa0/24 |
| CORE-SW | Fa0/23 | SW-DEPT3 | Fa0/24 |
| CORE-SW | Fa0/24 | SW-ADMIN | Fa0/24 |
| Each department switch | Fa0/1 to Fa0/4 | 4 PCs | FastEthernet0 |
| Each department switch | Fa0/5 | Printer | FastEthernet0 |
| SW-ADMIN | Fa0/5 | Server | FastEthernet0 |
| SW-ADMIN | Fa0/6 | Printer | FastEthernet0 |
| R1 | Gig0/1 | ISP | Gig0/0 |
| ISP | Gig0/1 | PUBLIC-SRV | FastEthernet0 |

## Step 1: VLANs and trunks

A VLAN (Virtual LAN) splits one physical switch into several separate networks. PCs in one VLAN can talk only to PCs in the same VLAN. Traffic to another VLAN must go through the router.

- **Access port:** one device, one VLAN. Used for PCs, printers and servers.
- **Trunk port:** carries many VLANs on one cable using 802.1Q tags. Used between switches and to the router.

The VLAN number is only an ID. It must be the same in three places: `vlan 10`, `switchport access vlan 10`, and `encapsulation dot1Q 10` on the router.

### CLI modes

| Prompt | Mode | What you can do |
| --- | --- | --- |
| `Switch>` | User mode | View only. Type `enable`. |
| `Switch#` | Privileged mode | `show` commands and save |
| `Switch(config)#` | Global config | Hostname, create VLANs |
| `Switch(config-if)#` | Interface config | Port settings |

`exit` goes back one level. `end` jumps straight back to `#`.

### CORE-SW

The core switch has no PCs, so all its ports are trunks.

```
enable
configure terminal
hostname CORE-SW
vlan 10
name DEPT1
vlan 20
name DEPT2
vlan 30
name DEPT3
vlan 40
name ADMIN
exit
interface range fastEthernet0/1 - 24
switchport mode trunk
exit
interface range gigabitEthernet0/1 - 2
switchport mode trunk
end
write memory
```

### Access switches

Example for SW-DEPT1 (VLAN 10). Use VLAN 20 and `DEPT2` on SW-DEPT2, and VLAN 30 and `DEPT3` on SW-DEPT3.

```
enable
configure terminal
hostname SW-DEPT1
vlan 10
name DEPT1
exit
interface range fastEthernet0/1 - 5
switchport mode access
switchport access vlan 10
exit
interface fastEthernet0/24
switchport mode trunk
end
write memory
```

On SW-ADMIN, use VLAN 40 and `ADMIN`, and put `fastEthernet0/1 - 6` in the VLAN (4 PCs, the server and the printer).

### Check

| Command | Shows | Good result |
| --- | --- | --- |
| `show vlan brief` | VLANs and their ports | Your VLAN with Fa0/1 to Fa0/5 |
| `show interfaces trunk` | Trunk ports | Fa0/24 is `trunking` and your VLAN is allowed |

## Step 2: Router and inter-VLAN routing

Different VLANs cannot talk to each other without a router. The router has one cable to CORE-SW, so we use **router-on-a-stick**: one physical port with four virtual sub-interfaces, one per VLAN. Each sub-interface is the gateway of its VLAN.

| Sub-interface | VLAN | IP (gateway) |
| --- | --- | --- |
| Gig0/0.10 | 10 | 192.168.10.1 |
| Gig0/0.20 | 20 | 192.168.20.1 |
| Gig0/0.30 | 30 | 192.168.30.1 |
| Gig0/0.40 | 40 | 192.168.40.1 |

```
enable
configure terminal
hostname R1
interface gigabitEthernet0/0
no shutdown
exit
interface gigabitEthernet0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
interface gigabitEthernet0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit
interface gigabitEthernet0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
exit
interface gigabitEthernet0/0.40
encapsulation dot1Q 40
ip address 192.168.40.1 255.255.255.0
end
write memory
```

Check with `show ip interface brief`. You should see four sub-interfaces with the correct IPs and status `up` / `up`. The physical `Gig0/0` shows `unassigned`, which is normal because the IPs are on the sub-interfaces.

## Step 3: Static IPs and ping tests

First, every PC, printer and server got a static IP, subnet mask and default gateway. Then the network was tested with ping.

What the ping results mean:

| Result | Meaning |
| --- | --- |
| First packet `Request timed out`, the rest `Reply` | Normal. Devices learn MAC addresses with ARP on the first packet. |
| TTL = 128 | Both devices are in the same VLAN. No router was crossed. |
| TTL = 127 | The packet crossed one router, so inter-VLAN routing works. |
| TTL = 126 | The packet crossed two routers (R1 and ISP), like a ping to the internet. |

TTL is the "life" of a packet. It goes down by 1 at every router.

Tests that passed:

| Test | Result |
| --- | --- |
| DEPT1 PC to DEPT1 printer (192.168.10.15) | 4 replies, TTL 128 |
| DEPT1 PC to DEPT2 printer (192.168.20.15) | 3 replies, TTL 127 |
| DEPT1 PC to DEPT3 PC (192.168.30.11) | 4 replies, TTL 127 |
| Administration PC to server (192.168.40.10) | 4 replies, TTL 128 |
| Administration PC to DEPT1 PC (192.168.10.14) | 3 replies, TTL 127 |

## Step 4: DHCP

DHCP gives IP address, subnet mask, gateway and DNS to devices automatically. Doing it by hand on every PC is slow and causes mistakes like duplicate IPs.

DHCP works in 4 steps (DORA):

1. **Discover:** the PC asks, "Is there a DHCP server?"
2. **Offer:** the server says, "You can have 192.168.10.100."
3. **Request:** the PC says, "I accept that address."
4. **Acknowledge:** the server confirms the address.

### Pools on the server

On the server, open `Services > DHCP`, turn the service **On**, and add one pool per VLAN:

| Pool | Default gateway | DNS server | Start IP | Mask | Max users |
| --- | --- | --- | --- | --- | --- |
| DEPT1 | 192.168.10.1 | 192.168.40.10 | 192.168.10.100 | 255.255.255.0 | 50 |
| DEPT2 | 192.168.20.1 | 192.168.40.10 | 192.168.20.100 | 255.255.255.0 | 50 |
| DEPT3 | 192.168.30.1 | 192.168.40.10 | 192.168.30.100 | 255.255.255.0 | 50 |
| ADMIN | 192.168.40.1 | 192.168.40.10 | 192.168.40.100 | 255.255.255.0 | 50 |

> **Warning:** Do not edit the default `serverPool`. Editing it crashed Packet Tracer. Always create new pools with the **Add** button, not **Save**.

### Helper address on the router

The DHCP request of a PC is a broadcast, and a router does not forward broadcasts to other VLANs. The server is only in VLAN 40, so requests from the other VLANs would never reach it. The `ip helper-address` command tells the router to forward DHCP requests straight to the server:

```
enable
configure terminal
interface gigabitEthernet0/0.10
ip helper-address 192.168.40.10
exit
interface gigabitEthernet0/0.20
ip helper-address 192.168.40.10
exit
interface gigabitEthernet0/0.30
ip helper-address 192.168.40.10
end
write memory
```

VLAN 40 does not need it because the server is already in that network. The router tells the server which VLAN the request came from, so the server uses the right pool. This is how one server serves four networks.

### Test

On a PC, open `Desktop > IP Configuration` and choose **DHCP**. PC0 received `192.168.10.100`, gateway `192.168.10.1` and DNS `192.168.40.10`. A DEPT3 PC received `192.168.30.100`. The server itself stays static because it is the one giving the addresses.

## Step 5: Web server and DNS

The Administration server hosts the university website, and DNS gives it a name.

| Service | Job |
| --- | --- |
| Web server (HTTP) | Stores and serves the website pages |
| DNS | Turns a name into an IP address |

### Web server

1. On the server, open `Services > HTTP` and turn HTTP **On**.
2. Click **(edit)** next to `index.html`, delete the old code and paste the page below.
3. Click **Save**.

```html
<html>
<head><title>University</title></head>
<body>
<h1>Welcome to Our University</h1>
<p>Computer Network Project</p>
<ul>
<li>Department 1</li>
<li>Department 2</li>
<li>Department 3</li>
<li>Administration</li>
</ul>
</body>
</html>
```

Test: in a PC's Web Browser, open `192.168.40.10`. The "Welcome to Our University" page should appear.

### DNS

1. On the server, open `Services > DNS` and turn DNS **On**.
2. Add this record:

| Name | Type | Address |
| --- | --- | --- |
| `www.university.edu.pk` | A Record | `192.168.40.10` |

PCs get the DNS server address (`192.168.40.10`) from DHCP. Test: open `www.university.edu.pk` in the Web Browser, or run `ping www.university.edu.pk`.

If you see `Host name unresolved`, DNS is off or the name is misspelled. If the page opens by IP but not by name, check the DNS record.

## Step 6: Security

Two basic protections were added: passwords on devices, and shutting down unused ports. Real networks also use ACLs, port security and SSH (see [Possible improvements](#possible-improvements)).

### Passwords

Run this on all 6 devices (CORE-SW, the 3 department switches, SW-ADMIN and R1). Replace the placeholders with your own passwords and do not publish real passwords.

```
enable
configure terminal
no ip domain-lookup
enable secret <ENABLE_PASSWORD>
service password-encryption
line console 0
password <CONSOLE_PASSWORD>
login
exit
banner motd #Authorized Access Only#
end
write memory
```

| Command | Job |
| --- | --- |
| `no ip domain-lookup` | Stops the switch from waiting on DNS after a mistyped command |
| `enable secret` | Asks for a password before privileged mode, stored encrypted |
| `service password-encryption` | Hides the other passwords in the config |
| `line console 0`, `password`, `login` | Asks for a password when you open the CLI |
| `banner motd` | Shows a warning message at login |

### Shut down unused ports

An empty port lets anyone plug in a device. Ports that are not used are shut down.

| Switch | Ports in use | Ports shut down |
| --- | --- | --- |
| CORE-SW | Fa0/1, Fa0/21 to Fa0/24 | Fa0/2 to Fa0/20, Gig0/1, Gig0/2 |
| SW-DEPT1, 2, 3 | Fa0/1 to Fa0/5, Fa0/24 | Fa0/6 to Fa0/23, Gig0/1, Gig0/2 |
| SW-ADMIN | Fa0/1 to Fa0/6, Fa0/24 | Fa0/7 to Fa0/23, Gig0/1, Gig0/2 |

Example for SW-DEPT1:

```
enable
configure terminal
interface range fastEthernet0/6 - 23
shutdown
exit
interface range gigabitEthernet0/1 - 2
shutdown
end
write memory
```

Check with `show ip interface brief`: unused ports show `administratively down`, used ports show `up`. If a working device suddenly stops, its port may have been shut down by mistake. Use `no shutdown` on that port to bring it back.

## Step 7: ISP, NAT and internet access

A second router (ISP) and a server (PUBLIC-SRV) stand in for the internet.

| Term | Meaning |
| --- | --- |
| Private IP | `192.168.x.x`, works only inside the university |
| Public IP | Works on the internet, here `200.1.1.1` |
| Default route | Tells R1 to send unknown networks to the ISP |
| NAT / PAT | Changes private IPs into one public IP |

### ISP router

```
enable
configure terminal
hostname ISP
no ip domain-lookup
interface gigabitEthernet0/0
ip address 200.1.1.2 255.255.255.252
no shutdown
exit
interface gigabitEthernet0/1
ip address 8.8.8.1 255.255.255.0
no shutdown
end
write memory
```

PUBLIC-SRV uses the static IP `8.8.8.8`, mask `255.255.255.0` and gateway `8.8.8.1`.

### R1 internet port

```
interface gigabitEthernet0/1
ip address 200.1.1.1 255.255.255.252
no shutdown
```

Check from R1 with `ping 200.1.1.2`. Five replies (`!!!!!`) mean the link works.

### Default route and NAT on R1

```
configure terminal
ip route 0.0.0.0 0.0.0.0 200.1.1.2
access-list 1 permit 192.168.0.0 0.0.255.255
interface gigabitEthernet0/0.10
ip nat inside
exit
interface gigabitEthernet0/0.20
ip nat inside
exit
interface gigabitEthernet0/0.30
ip nat inside
exit
interface gigabitEthernet0/0.40
ip nat inside
exit
interface gigabitEthernet0/1
ip nat outside
exit
ip nat inside source list 1 interface gigabitEthernet0/1 overload
end
write memory
```

| Command | Meaning |
| --- | --- |
| `ip route 0.0.0.0 0.0.0.0 200.1.1.2` | Send all unknown traffic to the ISP |
| `access-list 1 permit 192.168.0.0 0.0.255.255` | Allow all `192.168.x.x` addresses to use NAT |
| `ip nat inside` | This sub-interface faces the university |
| `ip nat outside` | This port faces the internet |
| `... overload` | Many private IPs share one public IP (PAT) |

### Proof that it works

- A PC pinged `8.8.8.8` successfully with TTL 126 (two routers crossed).
- The PC's Web Browser opened the PUBLIC-SRV page at `8.8.8.8`.
- `show ip nat translations` on R1 showed `200.1.1.1:1025` mapped from `192.168.10.102` to `8.8.8.8:80`. A DEPT1 PC's private IP became the public IP on the internet.

## Step 8: Final testing

| # | Test | From | Command or action | Expected result |
| --- | --- | --- | --- | --- |
| 1 | Same department | DEPT1 PC | Ping a printer in the same department | Reply, TTL 128 |
| 2 | Another department | DEPT1 PC | Ping a device in DEPT2 | Reply, TTL 127 |
| 3 | Server | DEPT3 PC | `ping 192.168.40.10` | Reply, TTL 127 |
| 4 | DHCP | Any PC | IP Configuration set to DHCP | IP near `192.168.x.100` |
| 5 | Website and DNS | Any PC | Open `www.university.edu.pk` | University page |
| 6 | Internet | Any PC | `ping 8.8.8.8` | Reply, TTL 126 |
| 7 | Internet website | Any PC | Open `8.8.8.8` in the browser | PUBLIC-SRV page |
| 8 | NAT | R1 | `show ip nat translations` | `200.1.1.1` entries with `192.168.x.x` |
| 9 | Router | R1 | `show ip interface brief` | 4 sub-interfaces `up/up` |
| 10 | VLANs | SW-DEPT1 | `show vlan brief` | VLAN 10 with Fa0/1 to Fa0/5 |
| 11 | Trunk | CORE-SW | `show interfaces trunk` | Ports `trunking`, VLANs 10, 20, 30, 40 active |

## Common mistakes and fixes

| Problem or error | Cause | Fix |
| --- | --- | --- |
| `% Invalid input detected` after `configure terminal` or `vlan 10` | The prompt was `Switch>` | Type `enable` first |
| `Translating "..."` and a long wait | A mistyped command is treated as a hostname | Use `no ip domain-lookup`, or press Ctrl+Shift+6 |
| Error on `host name SW-ADMIN` | The command is one word | Use `hostname SW-ADMIN` |
| Error on `wrtie memory` | Typing mistake | Use `write memory` |
| `Bad mask /32 for address` | Mask `255.255.255.255` was typed | Use `255.255.255.252` for a /30 link |
| `Invalid input` after typing a password | The password was typed as a command while already logged in | Passwords are asked only when opening the CLI |
| Error on `encapsulation` or `ip address` | Not inside a sub-interface, or `ip` was mistyped | First enter `interface gigabitEthernet0/0.10`, then the command |
| First ping `Request timed out` | ARP | Normal, wait for the next packets |
| DHCP `request failed` | Can happen on the first try | Click Static, then DHCP again |
| Packet Tracer crashes when editing `serverPool` | Packet Tracer bug | Do not edit `serverPool`. Reopen the file or add a new server |
| `serverPool` Remove button is grey | The default pool cannot be removed | Leave it alone |
| PC cannot ping `200.1.1.2` | ISP does not know the 192.168.x.x networks | Works after NAT is configured |

Troubleshooting order: cable and link (green?), then port VLAN (`show vlan brief`), then trunk (`show interfaces trunk`), then IP and gateway, and finally the router (`show ip interface brief`).

## Glossary

| Term | Meaning |
| --- | --- |
| Router | Connects different networks and passes traffic between them |
| Switch | Connects devices in the same network |
| Core switch | The central switch that links the router and the other switches |
| Access switch | The switch that PCs and printers connect to |
| Straight-through cable | Connects different device types (PC to switch) |
| Cross-over cable | Connects the same device types (switch to switch) |
| IP address | The address of a device on a network |
| Subnet mask | Shows which part of an IP is the network |
| Default gateway | The router IP a PC uses to reach other networks |
| Static IP | An IP set by hand |
| DHCP | Gives IP settings automatically |
| DORA | Discover, Offer, Request, Acknowledge |
| Pool | A group of IP addresses a DHCP server hands out |
| Helper address | Router setting that forwards DHCP requests to a server in another VLAN |
| DNS | Turns names into IP addresses |
| A record | A DNS entry that links a name to an IP |
| VLAN | A software-made separate network on a switch |
| Access port | A port for one device in one VLAN |
| Trunk port | A port that carries many VLANs |
| 802.1Q (dot1Q) | The trunk protocol that tags each packet with its VLAN |
| Router-on-a-stick | Inter-VLAN routing over one router cable |
| Sub-interface | A virtual port inside a physical router port |
| NAT / PAT | Changes private IPs into a public IP |
| Default route | A route used for all unknown networks (`0.0.0.0/0`) |
| ARP | Finds a MAC address from an IP address |
| TTL | The life of a packet, reduced by 1 at each router |
| Ping | A test that checks if another device replies |
| CLI | Command Line Interface |

## Possible improvements

| Idea | Benefit |
| --- | --- |
| ACLs | Block student VLANs from reaching the Administration PCs and server |
| Port security | Allow only known devices on a port |
| SSH | Manage switches securely from far away instead of Telnet |
| Wi-Fi access points | Wireless access in each department |
| Redundancy (2 core switches, EtherChannel) | The network keeps working if a link or switch fails |
| OSPF | Routers learn routes automatically when there are many routers |
| Guest VLAN | Limited access for visitors |


## How to open the project

1. Install Cisco Packet Tracer.
2. Open the `.pkt` file from this repository.
3. Follow the steps above to inspect or rebuild each part.
