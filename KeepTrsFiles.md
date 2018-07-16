<span id="KeepTrsFiles"></span>

Next: [KeepTrsMail](KeepTrsMail#KeepTrsMail), Previous: [IgnoreSeen](IgnoreSeen#IgnoreSeen), Up: [Keywords](Keywords#Keywords)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="KeepTrsFiles-1"></span>

#### 3.2.14 KeepTrsFiles

<span id="index-KeepTrsFiles"></span>

Syntax:  
`keepTrsFiles <bool>`

Example:  
`keepTrsFiles`

Leave transit (routed) files in `Inbound` directory. If this statement is ommitted transit files wouldn’t be kept. Default is "off".

File route possible with "Att" attribute in message header and file name in subject line.

This statement cannot be repeated.

See [RouteFile](RouteFile#RouteFile).
