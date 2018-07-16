<span id="ReducedSeenBY"></span>

Next: [RescanGrp](RescanGrp.md#RescanGrp), Previous: [PktSize](PktSize.md#PktSize), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="ReducedSeenBY-1"></span>

#### 3.4.25 ReducedSeenBY

<span id="index-ReducedSeenBY"></span>

Syntax:  
`ReducedSeenBY <bool>`

Example:  
`ReducedSeenBY on`

This statement turns on/off reduced seen-by algorithm (FSC-0093)

``` example
RSB algorithm
-------------
1) add own system to the PATH.
2) all area links not contained in the RSB qualify as recipients.
3) strip RSB addresses not matching an address in the PATH, then
   add own address(es) to the RSB set if not already contained.
4) add recipients to RSB, sort RSB and forward mail to recipients.
```

This statement can only be repeated for different links.
