<span id="RecodeMsgBase"></span>

Next: [Remap](Remap.md#Remap), Previous: [ProcessPkt](ProcessPkt.md#ProcessPkt), Up: [Keywords](Keywords.md#Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="RecodeMsgBase-1"></span>

#### 3.2.23 RecodeMsgBase

<span id="index-RecodeMsgBase"></span>

Syntax:  
`recodeMsgBase <bool>`

Example:  
`recodeMsgBase off`

Defaults:  
`recodeMsgBase on`

This statement specifies if we should recode messages when put/get them to/from message base. So you can keep message base in transport charset and configs/other local files in local one.

This statement cannot be repeated.
