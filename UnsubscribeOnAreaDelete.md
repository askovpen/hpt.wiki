<span id="UnsubscribeOnAreaDelete"></span>

Previous: [SendNotifyMessages](SendNotifyMessages.md#SendNotifyMessages), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="UnsubscribeOnAreaDelete-1"></span>

#### 3.4.29 UnsubscribeOnAreaDelete

<span id="index-UnsubscribeOnAreaDelete"></span>

Syntax:  
`unsubscribeOnAreaDelete <bool>`

Example:  
`unsubscribeOnAreaDelete yes`

If unsubscribeOnAreaDelete is true, link will receive unsubscribe request ("-area" if [AdvancedAreafix](AdvancedAreafix.md#AdvancedAreafix) is off for the link and "~area" if it is on) to his areafix when subscribed area is deleted. An area may be deleted when default uplink (`-def`) unsubscribes from the area or some link deletes this area by "~area" command ([LinkGrp](LinkGrp.md#LinkGrp) for the link that deletes an area must be the same as EchoArea’s `-g <group>`). You may also delete an area yourself by running the following command:
`hpt afix <your main AKA> ~area`
Here `<your main AKA>` is your main address. See [address](../fidoconfig/address.md#address) in FidoConfig Manual.

By default is off, i.e. do not send unsubscribe request.

This statement can only be repeated for different links.
