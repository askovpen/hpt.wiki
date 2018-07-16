<span id="StatLog"></span>

Next: [TempInbound](TempInbound.md#TempInbound), Previous: [RulesDir](RulesDir.md#RulesDir), Up: [Files and Paths](Files-and-Paths.md#Files-and-Paths)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="StatLog-1"></span>

#### 3.3.15 StatLog

<span id="index-StatLog"></span>

Syntax:  
`statlog <file>`

Example:  
`statlog /var/spool/fido/stat.log`

After tossing (hpt toss), it is checked if there is new personal mail (netmail or personal echo mail). If that’s true, it is checked if statlog is defined in config. If yes, then it is checked if the log file exists. If not, then it is created and the number of received netmails or/and personal echo mails is written to the log file. Otherwise, if the file exists, the old counter will be read, added to the new counter and written the actual counter. The log file looks like this: netmail: x CC: x Whereas x is the number of mails. If the log file exists, one of the two or both lines exist.

This is for utils, which can show you how many personal mail you got. The log file is not removed by hpt, only by the util that uses it. Or you could write in your toss script something like this: if exist stat.log type stat.log if exist stat.log del stat.log&gt;nul

This statement cannot be repeated.
