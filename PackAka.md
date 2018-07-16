<span id="PackAka"></span>

Next: [PktSize](PktSize.md#PktSize), Previous: [NoRules](NoRules.md#NoRules), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="PackAka-1"></span>

#### 3.4.23 PackAka

<span id="index-PackAka"></span>

Syntax:  
`PackAka <addr>`

Example:  
`PackAka 2:4600/220`

This statement sets the aka to which the echomail and fileechos will be sent (Pack echomail and fileechos via third link). The PackAka link used only in BSO, fileboxes and arcmail filename creation, therefore the PackAka link may not present in config.

This feature may be used for simple echomail routing.

This statement can only be repeated for different links.
