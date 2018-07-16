<span id="CarbonFromArea"></span>

Next: [CarbonGroups](CarbonGroups.md#CarbonGroups), Previous: [CarbonFrom](CarbonFrom.md#CarbonFrom), Up: [Carbon Copy](Carbon-Copy.md#Carbon-Copy)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="CarbonFromArea-1"></span>

#### 3.5.8 CarbonFromArea

<span id="index-CarbonFromArea"></span>

Syntax:  
`CarbonFromArea <pattern>`

Example:  
`CarbonFromArea Interuser`

Only messages that are written in this areas will be copied. Use it in combination with CarbonRule to prevent that all messages from an area are copied.

See [CarbonRule](CarbonRule.md#CarbonRule).

Another example:

``` example
CarbonFromArea Interuser
CarbonRule NOT
CarbonText " Israel "
CarbonCopy my.news
```

&lt;pattern&gt; is the mask for area name, defined after EchoArea or NetMailArea.

This statement can be repeated.
