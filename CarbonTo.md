<span id="CarbonTo"></span>

Next: [ExcludePassthroughCarbon](ExcludePassthroughCarbon.md#ExcludePassthroughCarbon), Previous: [CarbonText](CarbonText.md#CarbonText), Up: [Carbon Copy](Carbon-Copy.md#Carbon-Copy)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="CarbonTo-1"></span>

#### 3.5.18 CarbonTo

<span id="index-CarbonTo"></span>

Syntax:  
`carbonTo <pattern>`

Example:  
`carbonTo Max Levenkov`
`carbonCopy my.echomail`

If an echomail is tossed whose to-field matched &lt;pattern&gt;, the echomail is copied to the area specified by the `CarbonCopy` keyword or moved to the area specified by the `CarbonMove` keyword. The names must be an exact match.

You can enclose &lt;pattern&gt; into quotes ("&lt;pattern&gt;").

This statement can be repeated.
