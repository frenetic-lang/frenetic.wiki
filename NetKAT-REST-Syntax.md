The NetKAT REST syntax is used underneath the covers for the `http-controller` subcommand.  The Frenetic Python library translates Python objects to REST/JSON calls to Frenetic.  You can use REST/JSON from any other programming language to create your own bindings.  

This syntax has the following benefits:

* It's usable by any programming language that speaks REST and JSON
* You can write dynamic programs with whatever native language constructs you feel comfortable with.  Then simply convert them to JSON and REST to make Frenetic do the hard work.  

And the following limitations:

* REST and JSON can be verbose

## Predicates

A _predicate_ is a boolean condition for matching packets.  It's generally used in `filter` and `IfThenElse` policies,
outlined in the next section.  

### Special Primitives

| Predicate                   | Matches Packets With... |
| --------------------------- | --------------------------------- |
| {"type":"false"}                     | matches no packets  |
| ("type":"true"}                      | matches all packets |

### Field Match Primitives

In JSON, the predicate looks like:

```
  { "type": "test", "header": "ethdst", "value": 12384671234 }
```

Values are generally strings or integers.  The exception are `ip4src` and `ip4dst` which can be a single host or a network with a mask

```
  { "type": "test", "header": "ip4src", "value": {"addr":"192.168.56.123"} }
  { "type": "test", "header": "ip4src", "value": {"addr":"192.168.56.0", "mask":24} }
```

... and Location, which can reference a physical port:

```
  { "type": "test", "header": "location", "value": {"type":"physical", "port": 1} }
```

| Header                   | Matches Packets With... |
| --------------------------- | --------------------------------- |
| `ethdst`  | Ethernet destination address: most common format is 6-byte colon-separated hex   |
| `ethsrc`  | Ethernet source address  |
| `ethtype`            | Ethernet type.  For VLAN packets, this is the type of the inner packet, per OpenFlow 1.0 |
| `ip4dst`   | IPv4 desintation address: see above for formats |
| `ip4src`   | IPv4 source address |
| `ipproto`               | IPv4 protocol number or ARP opcode.  Must be decimal and fit in 16 bits. | 
| `location`                  | Ingress port number.  See above for format.  Must be less than 65520 |
| `switch`          | Ingress switch datapath ID. |
| `tcpsrcport`        | TCP/UDP source port |
| `tcpdstport`           | TCP/UDP destination port. |
| `vlan`               | VLAN id. |
| `vlanpcp` | VLAN PCP. priority code point. |
