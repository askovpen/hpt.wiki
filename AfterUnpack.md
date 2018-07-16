<span id="AfterUnpack"></span>

Next: [AreafixFromPkt](AreafixFromPkt.md#AreafixFromPkt), Previous: [AddToSeen](AddToSeen.md#AddToSeen), Up: [Keywords](Keywords.md#Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="AfterUnpack-1"></span>

#### 3.2.2 AfterUnpack

<span id="index-AfterUnpack"></span>

Syntax:  
`afterUnpack <string>`

Example:  
`afterUnpack pktpack /home/fido/in.tmp/*.pkt`

This &lt;string&gt; is executed after unpacking arcmail bundle. You may process your pkt files in `tempInbound` directory with external utility.

This statement cannot be repeated.
