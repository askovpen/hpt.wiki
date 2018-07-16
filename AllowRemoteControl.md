<span id="AllowRemoteControl"></span>

Next: [ArcmailSize](ArcmailSize.md#ArcmailSize), Previous: [AllowPktAddrDiffer](AllowPktAddrDiffer.md#AllowPktAddrDiffer), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="AllowRemoteControl-1"></span>

#### 3.4.4 AllowRemoteControl

<span id="index-AllowRemoteControl"></span>

Syntax:  
`allowRemoteControl <bool>`

Example:  
`allowRemoteControl on`

If this keyword is `on` then link can do remote control using areafix. Sending command "%from &lt;addr&gt;" (where &lt;addr&gt; is the address of any link, defined in config) he makes areafix behave as if the message came from that link.

You should enable this keyword only for yourself or cosysop, as it allows changing other links’ subscription and settings without knowing their passwords.

The default state if `off`: remote control is disabled.

This statement can only be repeated for different links.
