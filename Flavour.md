<span id="Flavour"></span>

Next: [ForwardPkts](ForwardPkts.md#ForwardPkts), Previous: [EchoMailFlavour](EchoMailFlavour.md#EchoMailFlavour), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="Flavour-1"></span>

#### 3.4.14 Flavour

<span id="index-Flavour"></span>

Syntax:  
`flavour <hold | normal | crash | direct | immediate>`

Example:  
`flavour hold`

This statement sets the flavours for netmail, echomail and fileechoes simultaneously. Note that you can combine this with `netMailFlavour`, `echoMailFlavour` or `fileEchoFlavour`; in this case the latest flavour is applied.

This statement can only be repeated for different links.
