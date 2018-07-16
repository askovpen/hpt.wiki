<span id="CarbonCopy"></span>

Next: [CarbonDelete](CarbonDelete.md#CarbonDelete), Previous: [CarbonAndQuit](CarbonAndQuit.md#CarbonAndQuit), Up: [Carbon Copy](Carbon-Copy.md#Carbon-Copy)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="CarbonCopy-1"></span>

#### 3.5.3 CarbonCopy

<span id="index-CarbonCopy"></span>

Syntax:  
`carbonCopy <area-tag>`

Example:  
`carbonCopy written.from.points`

This statement sets the area for the previous carbon{Addr|To|From|Kludge|Subj|Text} statement.

If no `EchoArea` defined to copy, the carbon msgs goes to the `BadArea`.

Note: You cannot carbonCopy a message from EchoArea to NetmailArea and vice versa.

This statement can be placed after different carbon{Addr|To|From|Kludge|Subj|Text} statements.

See [CarbonMove](CarbonMove.md#CarbonMove).
