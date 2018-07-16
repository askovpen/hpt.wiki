<span id="AllowPktAddrDiffer"></span>

Next: [AllowRemoteControl](AllowRemoteControl.md#AllowRemoteControl), Previous: [AllowEmptyPktPwd](AllowEmptyPktPwd.md#AllowEmptyPktPwd), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="AllowPktAddrDiffer-1"></span>

#### 3.4.3 AllowPktAddrDiffer

<span id="index-AllowPktAddrDiffer"></span>

Syntax:  
`allowPktAddrDiffer <bool>`

Example:  
`allowPktAddrDiffer on`

This keyword is useful if your link has more than one addresses, and therefore the address in PKT header of his areafix request may be different from the address in MSG header.

The default state if `off`: in this case such letters won’t be processed by your areafix. The state `on` makes areafix ignore this error.

This statement can only be repeated for different links.
