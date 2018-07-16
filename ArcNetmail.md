<span id="ArcNetmail"></span>

Next: [Areafix](Areafix.md#Areafix), Previous: [ArcmailSize](ArcmailSize.md#ArcmailSize), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="ArcNetmail-1"></span>

#### 3.4.6 ArcNetmail

<span id="index-ArcNetmail"></span>

Syntax:  
`arcnetmail <bool>`

Example:  
`arcnetmail on`

This keyword is useful if you want to compress netmail for this link and pack it into arcmail bundles or to filebox like echomail. A netmail message will be packed and compressed into a bundle only if its flavour is equal to `EchoMailFlavour` for this link.

The default state if `off`: in this case netmail will be written to ut-file (i.e. \*.?ut) and will not compressed.

This statement can only be repeated for different links.
