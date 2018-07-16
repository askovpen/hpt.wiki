<span id="BeforePack"></span>

Next: [BundleNameStyle](BundleNameStyle.md#BundleNameStyle), Previous: [AutoPassive](AutoPassive.md#AutoPassive), Up: [Keywords](Keywords.md#Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="BeforePack-1"></span>

#### 3.2.6 BeforePack

<span id="index-BeforePack"></span>

Syntax:  
`beforePack <string>`

Example:  
`beforePack pktpack /home/fido/out.tmp/*.pkt`

This &lt;string&gt; is executed before packing pkt files to arcmail bundles. You may process your pkt files in `tempOutbound` directory with external utility.

This statement cannot be repeated.
