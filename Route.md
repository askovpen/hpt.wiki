<span id="Route"></span>

Next: [RouteFile](RouteFile.md#RouteFile), Previous: [Remap](Remap.md#Remap), Up: [Keywords](Keywords.md#Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="Route-1"></span>

#### 3.2.25 Route

<span id="index-Route"></span>

Syntax:  
`route [<flavour>] <target> <linkWW> [<linkWW> ...]`

Example:  
`route crash 2:2433/1245 2:2433/* 2:2432/*`

This statement defines a route.

**flavour:**

1.  hold (.hut/.hlo)
2.  normal (.out/.flo)
3.  crash (.cut/.clo)
4.  direct (.dut./dlo)
5.  immediate (.iut/.ilo)

Flavour can be omitted if target is a link defined by `Link` section. In this case the link’s `netMailFlavour` is used as flavour.

**target:**

1.  &lt;addr&gt; - mail is routed to this address
2.  host - mail is routed to zone:net/0.0 address
3.  hub - hub-routing, does not use the hubs defined in the nodelist but uses the nodes: addr - (addr.node %100). e.g.: a mail to node 2:2433/1245 is send to 2:2433/1200, but a mail to node 2:2433/355 is send to 2:2433/300 which currently does not exist. BE CAREFUL!
4.  boss - mail is routed to zone:net/node.0 address
5.  no-route (noroute) - direct route according to current flavour
6.  no-pack (nopack) - don’t process this mail

linkWW is a DOS-style pattern with ? and \*.

Route statements are parsed in descending order: Pseudo-code:

``` example
  1) actual = first statement

  2) if linkWWW = msg-destination using pattern matching

  2a) take this routing and return

  2b) else actual = next statement

  3) jump to 2)
```

NOTE! This statement must occur after "link" sections.

This statement can be repeated.
