<span id="KludgeAreaNetmail"></span>

Next: [LinkWithImportLog](LinkWithImportLog.md#LinkWithImportLog), Previous: [KeepTrsMail](KeepTrsMail.md#KeepTrsMail), Up: [Keywords](Keywords.md#Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="KludgeAreaNetmail-1"></span>

#### 3.2.16 KludgeAreaNetmail

<span id="index-KludgeAreaNetmail"></span>

Syntax:  
`kludgeAreaNetmail <kill | ignore | echomail>`

Example:  
`kludgeAreaNetmail kill`

Default is "kill"

If message started with "AREA:NETMAIL" we have three ways:

1. kill this kludge. process message as netmail. 2. ignore this kludge. process message as netmail. 3. process message as echomail.

This statement cannot be repeated.
