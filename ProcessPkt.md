<span id="ProcessPkt"></span>

Next: [RecodeMsgBase](RecodeMsgBase#RecodeMsgBase), Previous: [PackNetMailOnScan](PackNetMailOnScan#PackNetMailOnScan), Up: [Keywords](Keywords#Keywords)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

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
