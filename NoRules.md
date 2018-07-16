<span id="NoRules"></span>

Next: [PackAka](PackAka.md#PackAka), Previous: [NetMailFlavour](NetMailFlavour.md#NetMailFlavour), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="NoRules-1"></span>

#### 3.4.22 NoRules

<span id="index-NoRules"></span>

Syntax:  
`norules <bool>`

Example:  
`norules on`

By default "norules off" i.e. send rules.

This statement points to areafix to not send area rules to link when link is subscribed to area and corresponding file is found in `RulesDir`.

This statement can only be repeated for different links.
