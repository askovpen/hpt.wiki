<span id="DupeBaseType"></span>

Next: [DupeHistoryDir](DupeHistoryDir#DupeHistoryDir), Previous: [AreasMaxDupeAge](AreasMaxDupeAge#AreasMaxDupeAge), Up: [Files and Paths](Files-and-Paths#Files-and-Paths)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="DupeBaseType-1"></span>

#### 3.3.3 DupeBaseType

<span id="index-DupeBaseType"></span>

Syntax:  
`dupeBaseType <TextDupes | HashDupes | HashDupesWMsgId | CommonDupeBase>`

Example:  
`dupeBaseType HashDupesWMsgId`

<!-- -->

TextDupes  
stores from, to, subj & msgid as text lines.

HashDupes  
stores src32 of from + to + subj + msgid.

HashDupesWMsgId  
same as HashDupes, but stores also msgid as text.

CommonDupeBase  
stores hashes of from + to + subj + areatag + msgid in one file (hpt\_base.dpa)

Default is `HashDupesWMsgId`.

This statement cannot be repeated.
