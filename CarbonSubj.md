<span id="CarbonSubj"></span>

Next: [CarbonText](CarbonText.md#CarbonText), Previous: [CarbonRule](CarbonRule.md#CarbonRule), Up: [Carbon Copy](Carbon-Copy.md#Carbon-Copy)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="CarbonSubj-1"></span>

#### 3.5.16 CarbonSubj

<span id="index-CarbonSubj"></span>

Syntax:  
`carbonSubj <pattern>`

Example:  
`carbonSubj beer`
`carbonCopy cc.beer`

If an echomail is tossed which has a subject line matched &lt;pattern&gt;, this echomail is copied to the area specified by the `CarbonCopy` keyword or moved to the area specified by the `CarbonMove` keyword. You can enclose &lt;pattern&gt; into quotes ("&lt;pattern&gt;").

This statement can be repeated.
