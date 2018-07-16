<span id="NoRules"></span>

Next: [PackAka](PackAka#PackAka), Previous: [NetMailFlavour](NetMailFlavour#NetMailFlavour), Up: [Link Keywords](Link-Keywords#Link-Keywords)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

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
