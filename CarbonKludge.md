<span id="CarbonKludge"></span>

Next: [CarbonMove](CarbonMove.md#CarbonMove), Previous: [CarbonKeepSb](CarbonKeepSb.md#CarbonKeepSb), Up: [Carbon Copy](Carbon-Copy.md#Carbon-Copy)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="CarbonKludge-1"></span>

#### 3.5.11 CarbonKludge

<span id="index-CarbonKludge"></span>

Syntax:  
`carbonKludge <pattern>`

Example:  
`carbonKludge MSGID: 2:5000/117.`
`carbonCopy written.by.points`

If an echomail is tossed which has a kludge line which includes the substring matches &lt;pattern&gt;, the echomail is copied to the area specified by the `CarbonCopy` keyword.

You can enclose &lt;pattern&gt; into quotes ("&lt;pattern&gt;").

``` example
carbonKludge "REPLY: 2:5000/117 "
```

This statement can be repeated.
