# NetKAT Surface Syntax

The NetKAT "native" syntax is used for the Frenetic subcommands `dump`, `compile-server` and `shell`.  It's also printed in log files when the `verbosity=debug` option for the `http-controller` subcommand.  NetKAT surface syntax files are usually stored in `.kat` files, but this extension is not required.   

This syntax has the following benefits:

* It's the most compact, least "noisy" of the NetKAT syntax choices
* It's easy to write experimental programs in it.  These programs can be fed to `dump` or `shell` to quickly examine
the resulting flow tables.  
* It's the syntax used in the Frenetic research papers (http://frenetic-lang.org) 

And the following limitations:

* It cannot express dynamic programs.   The rules expressed in a `.kat` file are fixed.
* It does not have any variables, loops, or other constructs
* It requires careful examination of precedence rules
* MAC addresses and other fields must be specified in decimal integer format, which is less common than hex format.

## Predicates

A _predicate_ is a boolean condition for matching packets.  It's generally used in `filter` and `IfThenElse` policies,
outlined in the next section.

### Primitives

| Predicate | Matches Packets With... |
| ------------- | ------------- |
| `false` | matches no packets  |
| `ethDst = 125344472129440`  | Ethernet destination address.  The MAC address must be specified as a decimal integer, and must be less than 48 bits   |
| `ethSrc = 125344472129440`  | Ethernet source address.  The MAC address must be specified as a decimal integer, and must be less than 48 bits   |
| `ethType = 2048` | Ethernet type.  For VLAN packets, this is the type of the inner packet, per OpenFlow 1.0 |
| `ip4Dst = 192.168.57.100` | IPv4 desintation address.  The address can either be a 4-byte dotted notation host, like `192.168.57.100` or a CIDR-format network as in `192.168.57.0/24` |
| `ip4Src = 192.168.57.100` | IPv4 source address.  The address can either be a 4-byte dotted notation host, like `192.168.57.100` or a CIDR-format network as in `192.168.57.0/24` |
| `ipProto = 6` | IPv4 protocol number or ARP opcode.  Must be decimal and fit in 16 bits. | 
| `port = 2` | Ingress port number.  Must be less than 65520 - in other words, it cannot be an OpenFlow special port. |
| `switch = 1981745` | Ingress switch datapath ID. |
| `tcpSrcPort = 12834` | TCP/UDP source port |
| `tcpDstPort = 80` | TCP/UDP destination port. |
| `true` | matches all packets |
| `vlan = 1000` | VLAN id. |
| `vlanPcp = 1` | VLAN PCP. priority code point. |

## Combinations

| Predicate | Matches Packets With... |
| ------------- | ------------- |
| `not pred` | the given predicate _not_ matching |
| `pred1 and pred2` | both pred1 and pred2 matching |
| `pred1 or pred2` | either pred1 or pred2 matching |

`and` has highest precedence, meaning it binds the most tightly and is executed first, followed by `or` then `not`.  This 
