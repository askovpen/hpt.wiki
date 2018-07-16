<span id="AdvancedAreafix"></span>

Next: [AllowEmptyPktPwd](AllowEmptyPktPwd.md#AllowEmptyPktPwd), Previous: [Link Keywords](Link-Keywords.md#Link-Keywords), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="AdvancedAreafix-1"></span>

#### 3.4.1 AdvancedAreafix

<span id="index-AdvancedAreafix"></span>

Syntax:  
`advancedareafix <bool>`

Example:  
`advancedareafix on`

If this statement is "on" and our system wants to delete an area from remote config then unsubscribe messages to areafix robot of this link look like "~areaname". The area on the remote system will be deleted from config file, if our system is allowed to delete this area ("allow area delete" in FastEcho, and [LinkGrp](LinkGrp.md#LinkGrp) must be the same as EchoArea’s `-g <group>` in HPT).

Our system sends deleting command only for systems with `AdvancedAreafix` and with [UnsubscribeOnAreaDelete](UnsubscribeOnAreaDelete.md#UnsubscribeOnAreaDelete) set to "on" and when default uplink (`-def`) unsubscribes from an EchoArea or some link deletes this area by "~areaname" command. Of course if this link has the rights to delete this area.

You may also delete an area yourself by running the following command:
`hpt afix <your main AKA> ~area`
Here `<your main AKA>` is your main address. See [address](../fidoconfig/address.md#address) in FidoConfig Manual.

If `AdvancedAreafix` for the link is "off" (default), then unsubscribe command "-areaname" is sent instead of delete command "~areaname".

This statement can only be repeated for different links.
