<span id="PackNetMailOnScan"></span>

Next: [ProcessPkt](ProcessPkt#ProcessPkt), Previous: [Origin](Origin#Origin), Up: [Keywords](Keywords#Keywords)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="PackNetMailOnScan-1"></span>

#### 3.2.21 PackNetMailOnScan

<span id="index-PackNetMailOnScan"></span>

Syntax:  
`PackNetMailOnScan <bool>`

Example:  
`PackNetMailOnScan off`

When PackNetMailOnScan is "on" (default) hpt packs netmail when doing "hpt scan" and netmail area is found in EchoTossLog file. When it is "off" hpt leaves netmail area(s) in EchoTossLog file until "hpt pack" is invoked.

This statement can be repeated (overrides old setting).
