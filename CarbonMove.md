<span id="CarbonMove"></span>

Next: [CarbonOut](CarbonOut.md#CarbonOut), Previous: [CarbonKludge](CarbonKludge.md#CarbonKludge), Up: [Carbon Copy](Carbon-Copy.md#Carbon-Copy)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="CarbonMove-1"></span>

#### 3.5.12 CarbonMove

<span id="index-CarbonMove"></span>

Syntax:  
`carbonMove <area-tag>`

Example:  
`carbonMove my.echomail`

This statement sets the area for the previous carbon{Addr|To|From|Kludge|Subj|Text} statement.

If no `EchoArea` defined to copy (or move), the carbon msgs goes to the `BadArea`.

Note: You cannot carbonMove a message from EchoArea to NetmailArea and vice versa.

Unlike `CarbonCopy` msg gets moved, not copied into this area.

This statement can be placed after different carbon{Addr|To|From|Kludge|Subj|Text} statements.

See [CarbonCopy](CarbonCopy.md#CarbonCopy).
