<span id="CarbonCopy"></span>

Next: [CarbonDelete](CarbonDelete#CarbonDelete), Previous: [CarbonAndQuit](CarbonAndQuit#CarbonAndQuit), Up: [Carbon Copy](Carbon-Copy#Carbon-Copy)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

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

See [CarbonMove](CarbonMove#CarbonMove).
