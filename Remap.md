<span id="Remap"></span>

Next: [Route](Route.md#Route), Previous: [RecodeMsgBase](RecodeMsgBase.md#RecodeMsgBase), Up: [Keywords](Keywords.md#Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="Remap-1"></span>

#### 3.2.24 Remap

<span id="index-Remap"></span>

Syntax:  
`Remap <ToName>,<ToAddress>,<NewAddress>`

Examples:  
-   `Remap Max Levenkov,2:5000/117,2:5000/117.1\n`
-   `Remap *,2:5000/117,2:5000/117.1`
-   `Remap Max Levenkov,*,2:5000/117.1`

Remap mail to other address. ToName **OR** ToAddress can be replaced with asterisk to match any value of ToName or ToAddress. Two asterisks can’t be defined together. **This statement does not touch TOPT & FMPT kludges.**

This statement can be repeated.
