<span id="ProcessPkt"></span>

Next: [RecodeMsgBase](RecodeMsgBase.md#RecodeMsgBase), Previous: [PackNetMailOnScan](PackNetMailOnScan.md#PackNetMailOnScan), Up: [Keywords](Keywords.md#Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="ProcessPkt-1"></span>

#### 3.2.22 ProcessPkt

<span id="index-ProcessPkt"></span>

Syntax:  
`processPkt <string>`

Example:  
`processPkt pktdate`

The &lt;string&gt; is executed before tossing each pkt file. You can fix your pkts using pktdate or any other tool before tossing them. Note that pkt file may be renamed depending of `tossingExt` token value.

This statement cannot be repeated.
