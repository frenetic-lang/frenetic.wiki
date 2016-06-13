# NetKAT Python Syntax

The NetKAT Python syntax requires the Frenetic Python extension to be installed (which is done by default on the
Frenetic User and Developer VM's).  Your Python SDN net app speaks to Frenetic through the REST/JSON interface,
but all those details are transparent to you.  

This syntax has the following benefits:

* You can write dynamic programs that change the NetKAT switch policy at will.  
* It uses Python, which is widely known and used.  And you can leverage all the Python constructs: variables, conditionals, loops, classes, etc.
* It has plenty of syntactic sugar to make writing programs easier than other NetKAT dialects.  For example, you can test a field against multiple values at once, and copy a packet with a single `SetPort` call.

And the following limitations:

* Because the dialect is function-call-based, you have to call constructs within constructs to set the precedence.  This makes programs more verbose.  (On the other hand, there are very few precedence rules to remember.)

## Predicates

A _predicate_ is a boolean condition for matching packets.  It's generally used in `filter` and `IfThenElse` policies,
outlined in the next section.

### Primitives

Each of the following primitives ending with `Eq` (except `IP4SrcEq` and `IP4DstEq`) have the following variants:

| Variant | Matches Packet with Ethernet Type...|
| --------------------------- | --------------------------------- |
| EthTypeEq(0x800) | Equal to 0x800 |
| EthTypeEq(0x800,0x806) | Equal to 0x800 OR 0x806 |
| EthTypeEq([0x800,0x806]) | Equal to 0x800 OR 0x806 |
| EthTypeNotEq(0x800) | Any except 0x800 |
| EthTypeNotEq(0x800,0x806) | Any except 0x800 OR 0x806 |
| EthTypeNotEq([0x800,0x806]) | Any except 0x800 OR 0x806 |


| Predicate                   | Matches Packets With... |
| --------------------------- | --------------------------------- |
| `False`                     | matches no packets  |
| `EthDstEq("01:4a:6f:22:1f:42")`  | Ethernet destination address: a string of 6-byte colon separated hex.  |
| `EthSrcEq("01:4a:6f:22:1f:42")`  | Ethernet source address: a string of 6-byte colon separated hex.   |
| `EthTypeEq(0x800)`            | Ethernet type.  For VLAN packets, this is the type of the inner packet, per OpenFlow 1.0 |
| IP4DstEq("192.168.57.100")`   | IPv4 desintation address: either host "192.168.57.100" or a network and mask  ("192.168.57.0",24)` |
| IP4SrcEq("192.168.57.100")`   | IPv4 source address: either host "192.168.57.100" or a network and mask  ("192.168.57.0",24)` |
| `IPProtoEq(6)`               | IPv4 protocol number or ARP opcode.  Must be decimal and fit in 16 bits. | 
| `PortEq(2)`                  | Ingress port number.  Must be less than 65520 |
| `SwitchEq(1981745)`          | Ingress switch datapath ID. |
| `TCPSrcPortEq(12834)`        | TCP/UDP source port |
| `TCPDstPortEq(80)`           | TCP/UDP destination port. |
| `True`                      | matches all packets |
| `VlanEq(1000)`               | VLAN id. |
| `VlanPcpEq(1)` | VLAN PCP. priority code point. |

## Combinations

| Predicate | Matches Packets With... |
| ------------- | ------------- |
| `( pred )` | the given predicate matching.  The parentheses technically do not nothing, but override precedence rules |
| `not pred` | the given predicate _not_ matching |
| `Not(pred)` | equivalent to `not pred` |
| `pred1 & pred2` | both pred1 and pred2 matching |
| `And(pred1, pred2, ...) | equivalent to `pred1 & pred2 & ...` |
| `pred1 | pred2` | either pred1 or pred2 matching |
| `Or(pred1, pred2, ...) | equivalent to `pred1 | pred2 | ...` |

`not` has highest precedence, meaning it binds the most tightly and is executed first, followed by `&` then `|`.  This is the precedence order found in most programming languages as well.  The functional versions of the predicates must be
composed like regular functions, and so the innermost predicates are evaluated first and precedence rules are not needed.  You can mix operators and function forms, but it's a best practice to use one or the other.

## Policies

A NetKAT policy directs the switch to perform an action on a packet.

THE STUFF below has not been converted to Python yet.  

### Primitives

| Policy | Does This With a Packet... |
| ------------- | ------------- |
| `drop` | Drops the packet  |
| `ethDst := 125344472129440`  | Sets the ethernet destination address: a decimal integer, less than 48 bits   |
| `ethSrc := 125344472129440`  | Sets the ethernet source address: a decimal integer, less than 48 bits   |
| `ethType := 2048` | Sets the ethernet type.  For VLAN packets, sets inner packet type |
| `filter pred` | Accepts all packets that meet the predicate.  Drops any other packets |
| `id` | Accepts all packets |
| `ip4Dst := 192.168.57.100` | Sets the IPv4 desintation address.  The address must be a 4-byte dotted notation host |
| `ip4Src := 192.168.57.100` | Sets the IPv4 source address.  The address must be a 4-byte dotted notation host |
| `ipProto := 6` | Sets the IPv4 protocol number or ARP opcode.  Must be decimal and fit in 16 bits. | 
| `port := 3` | Send packet to a particular egress port, an integer less than 65520 |
| `port := pipe("tag")` | Sends packet to the OpenFlow controller. |
| `port := query("tag")` | Counts packet in a statistics bucket named `tag`.  |
| `tcpSrcPort := 12834` | Sets the TCP/UDP source port |
| `tcpDstPort := 80` | Sets the TCP/UDP destination port. |
| `vlan := 1000` | Sets the VLAN id.  Implicitly wraps the packet in a VLAN header |
| `vlanPcp := 1` | Sets the VLAN PCP, priority code point. Implicitly wraps the packet in a VLAN header.|

### Combinations

| Policy | Does This With a Packet... |
| ------------- | ------------- |
| `( pol )` | Executes pol.  Technically the parentheses do nothing but overrides precedence rules. | 
| `pol1 ; pol2` | Executes pol1, then (possibly) pol2 in sequence.  |
| `pol1 | pol2` | Makes a virtual copy of the packet and simultaneously executes pol1 and pol2. |
| `begin pol end` | Executes pol.  Like parentheses, technically the `begin/end` does nothing but overrides precedence rules. | 
| `if pred then truepol else falsepol` | Evaluates the predicate and, if true, executes truepol.  Otherwise it executes falsepol |

`;` has the highest precedence, meaning it binds tighter than other operators and is executed first.  `|` has next 
highest, followed by `if-then-else`.  

### Example

```
filter switch = 1; begin
  if ethSrc=00:00:00:00:00:01 then port := 1
  else if ethSrc=00:00:00:00:00:02 then port := 2
  else if ethSrc=00:00:00:00:00:03 then port := 3
  else port := 4
end
|
filter switch = 2; begin
  filter (ethTyp=0x800 and ip4Src = 192.168.0.1); port := 1
  | filter (ethTyp=0x800 and ip4Src = 192.168.0.2); port := 2
  | filter (ethTyp=0x800 and ip4Src = 192.168.0.3); port := 3
end
```

Some more examples are in the code repository under `/examples`.  You can run these with `frenetic shell` using the
given Mininet canned or custom topology, then use `ping` in Mininet to test.  

| NetKAT File | Mininet Canned Toplogy | Mininet Custom Topology |
| -------| ------- | --------- |
| abfattree-test1.kat | `--topo=single,2 --mac` | |
| abfattree-testlocal.kat | | `sudo python examples/abfattree-testlocal.mn.py` |
| diamond.kat  | | `sudo python examples/diamond.py` |
| drop.kat | Any | Any |
| example1.kat | `--topo=single,3` | |
| test.kat | `--topo=single,2` | |
| tree-2-2.kat | `--topo=tree,2,2` | |

## Special Predicates and Policies for Global Compilation

The following policy can be used in a global NetKAT file for `frenetic dump global`.

| Policy | Does This To a Packet... |
| ------------- | ------------- |
| `sw1@p1 => sw2@p2` | Establishes a link between switch sw1, port p1 and switch sw2, port p2.  | 

Some example global compilations files are in the code repository under `/examples/global`.  See the README file
there for directions.

## Special Predicates and Policies for Virtual Compilation

Virtual predicates are generally used in the `vtopo`, `ving` `veg` and `vrel` files for `frenetic dump virtual`.  They can
also be used in `filter` and `if-then-else` in the `ving_pol` and `vpol` files.  

| Predicate     | Matches This Packet... |
| ------------- | ------------- |
| `vfabric = 1` | With the given virtual fabric  |
| `vport = 2`       | With the given virtual port  |
| `vswitch = 98745` | With the given virtual switch DPID  |

Virtual policies are generally used in the `ving_pol` and `vpol` files for `frenetic dump virtual`.

| Policy | Does This With a Packet... |
| ------------- | ------------- |
| `vsw1@vp1 => vsw2@vp2` | Establishes a virtual link between vswitch vsw1, port vp1 and vswitch vsw2, port vp2.  | 
| `vfabric := 1` | Sets the virtual fabric for the packet  |
| `vport := 2` | Sets the virtual port for the packet  |
| `vswitch := 98745` | Sets the virtual switch DPID for the packet  |

Some example global compilations files are in the code repository under `/examples/virtual`.  See the README file
there for directions.
