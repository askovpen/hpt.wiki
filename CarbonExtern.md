<span id="CarbonExtern"></span>

Next: [CarbonFrom](CarbonFrom#CarbonFrom), Previous: [CarbonExcludeFwdFrom](CarbonExcludeFwdFrom#CarbonExcludeFwdFrom), Up: [Carbon Copy](Carbon-Copy#Carbon-Copy)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="CarbonExtern-1"></span>

#### 3.5.6 CarbonExtern

<span id="index-CarbonExtern"></span>

Syntax:  
`carbonExtern <program name>`

Example:  
`carbonExtern douuedecode`

This statement specifies external program to run for the previous carbon{Addr|To|From|Kludge|Subj|Text} statement.

If this statement is ommitted and no `EchoArea` defined for move or copy, the carbon msgs gets copyed to the `BadArea`.

If program name is prepended with ’|’ sign, hpt tries to pass data thru the pipe, not temporary file.

This statement can be repeated for each different carbon{Addr|To|From|Kludge|Subj|Text} statement.
