<span id="TossingExt"></span>

Previous: [TearLine](TearLine.md#TearLine), Up: [Keywords](Keywords.md#Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="TossingExt-1"></span>

#### 3.2.32 TossingExt

<span id="index-TossingExt"></span>

Syntax:  
`TossingExt [<string>]`

Example:  
`TossingExt tos`

Extension of bundle & packet files will be changed to &lt;string&gt; before tossing (and before processPkt string executed if set). That may be used for preventing of permanent tossing fault because of bad file in inbound. Default extension: tos. `TossingExt` without parameter disables files renaming in tossing.

This statement cannot be repeated.
