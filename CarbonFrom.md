<span id="CarbonFrom"></span>

Next: [CarbonFromArea](CarbonFromArea.md#CarbonFromArea), Previous: [CarbonExtern](CarbonExtern.md#CarbonExtern), Up: [Carbon Copy](Carbon-Copy.md#Carbon-Copy)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="CarbonFrom-1"></span>

#### 3.5.7 CarbonFrom

<span id="index-CarbonFrom"></span>

Syntax:  
`carbonFrom <pattern>`

Example:  
``` example
carbonFrom Matthias Tichy
carbonCopy my.echomail
```

If an echomail is tossed whose from-field matched the pattern &lt;pattern&gt;, the echomail is copied to the area specified by the `CarbonCopy` keyword or moved to the area specified by the `CarbonMove` keyword. The names must be an exact match.

You can enclose &lt;string&gt; into quotes ("&lt;string&gt;").

This statement can be repeated.
