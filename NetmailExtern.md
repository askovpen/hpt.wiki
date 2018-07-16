<span id="NetmailExtern"></span>

Previous: [ExcludePassthroughCarbon](ExcludePassthroughCarbon.md#ExcludePassthroughCarbon), Up: [Carbon Copy](Carbon-Copy.md#Carbon-Copy)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="NetmailExtern-1"></span>

#### 3.5.20 NetmailExtern

<span id="index-NetmailExtern"></span>

Syntax:  
`netmailExtern <program name>`

Example:  
`netmailExtern douuedecode`

This statement specifies external program to run for the previous carbon{Addr|To|From|Kludge|Subj|Text} statement for netmail messages...

If this statement is ommitted and no `NetMailArea` defined for move or copy, the carbon msgs gets copyed to the `BadArea`.

If program name is prepended with ’|’ sign, hpt tries to pass data thru the pipe, not temporary file.

This statement can be repeated for each different carbon{Addr|To|From|Kludge|Subj|Text} statement.
