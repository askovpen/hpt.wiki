<span id="CarbonReason"></span>

Next: [CarbonRule](CarbonRule.md#CarbonRule), Previous: [CarbonOut](CarbonOut.md#CarbonOut), Up: [Carbon Copy](Carbon-Copy.md#Carbon-Copy)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="CarbonReason-1"></span>

#### 3.5.14 CarbonReason

<span id="index-CarbonReason"></span>

Syntax:  
`carbonReason <string>`

Example:  
`carbonText msged`
`carbonReason Found 'msged' in message`
`carbonCopy my.searches.echo`

This statement sets the ’reason string’ for the previous carbon{Addr|To|From|Kludge|Subj|Text} statement.

This string would be printed after ’ \* Forwarded ...’ line in message begining. That’s useful when many carbons are made to single area. No reason string is printed if this statement is ommitted.

This statement can be repeated for each different carbon{Addr|To|From|Kludge|Subj|Text} statement.
