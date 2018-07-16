<span id="AfterUnpack"></span>

Next: [AreafixFromPkt](AreafixFromPkt#AreafixFromPkt), Previous: [AddToSeen](AddToSeen#AddToSeen), Up: [Keywords](Keywords#Keywords)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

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
