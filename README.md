*This project has been created as part of the 42 curriculum by mteriier.*

# NetPractice

## Description

NetPractice is a hands-on introduction to computer networking. Its goal is to understand how **TCP/IP addressing** works by repairing small simulated networks.

The project is a series of **10 levels** solved in a web browser. Each level shows a broken network diagram made of hosts, switches, routers and sometimes the Internet, along with one or more goals such as "host A must reach host B". A goal is met by editing the unlocked fields: IP addresses, subnet masks and routes.

| Level | Main topic |
|-------|------------|
| 1 | Two hosts on the same network |
| 2 | Subnet mask notations, usable host addresses, reserved addresses |
| 3 | Several hosts connected through a switch |
| 4 | Router with several interfaces, non-overlapping subnets |
| 5 | Default gateway and host routes |
| 6 | Reaching the Internet, return route |
| 7 | Two routers, splitting a range into subnets |
| 8 | Two routers, Internet access and grouped return route |
| 9 | Larger network: switch, two routers, Internet |
| 10 | Final network combining all the previous concepts |

## Instructions

### Requirements

- Python 3, used as a local web server
- A web browser

There is nothing to compile.

### Running the training interface

Download the archive from the project page, extract it, then run the script from the extracted folder:

```bash
tar -xzf net_practice.1.10.tgz
cd net_practice
./run.sh
```

The script starts a local server and opens the browser. Press `Ctrl-C` to stop it.

If the script does not work, start the server manually from the same folder:

```bash
python3 -m http.server 49242
```

Then open <http://localhost:49242>.

### Solving and exporting a level

1. In the **Training** tab, enter your intranet login (`mteriier`). It determines the personal configuration, so it must be correct.
2. Edit the unshaded fields until every goal is reached.
3. Click **Check again** to test the configuration. The logs at the bottom of the page help explain failures.
4. Click **Get my config** to download the level as `levelN.json`, **before** moving on to the next level.

The **Evaluation** tab offers three random levels from 6 to 10, to be solved in 15 minutes.

### Submission

The **10 exported configuration files**, one per level, must be placed at the **root of the repository**:

```text
.
├── README.md
├── level1.json
├── level2.json
├── ...
└── level10.json
```

## Resources

### Networking concepts studied

- **TCP/IP addressing**: an IPv4 address is 32 bits long, split into a network part and a host part.
- **Subnet masks**: the mask defines where that split happens. `255.255.255.0` and `/24` are the same mask. Two interfaces on the same link must belong to the same network to communicate directly.
- **Network and broadcast addresses**: the first and last addresses of a subnet cannot be assigned to a host, so a `/N` subnet has `2^(32-N) - 2` usable addresses.
- **Reserved ranges**: `127.0.0.0/8` is for loopback. `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16` are private and not routed on the Internet.
- **Switches**: they connect devices within one network and do not route between networks.
- **Routers**: they connect different networks, with one interface in each. These networks must not overlap.
- **Default gateway**: the router address a host uses to reach anything outside its own network. It must be in the same network as the host.
- **Routing tables**: a route is written `destination => next hop`. `default` is equivalent to `0.0.0.0/0`. Replies need a valid route back too.
- **OSI layers**: switches work at layer 2 (data link, MAC addresses), and routers at layer 3 (network, IP addresses).

Common masks:

| CIDR | Mask | Addresses | Usable hosts |
|------|------|-----------|--------------|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

### References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4632: Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632)
- [Wikipedia: Subnet](https://en.wikipedia.org/wiki/Subnet)
- [Wikipedia: OSI model](https://en.wikipedia.org/wiki/OSI_model)
- [Cloudflare Learning Center: What is a subnet?](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/)

### Use of AI

Claude (Anthropic) was used to write this README: its structure, the summary of the networking concepts and the list of references.
