<span id="SendNotifyMessages"></span>

Next: [UnsubscribeOnAreaDelete](UnsubscribeOnAreaDelete#UnsubscribeOnAreaDelete), Previous: [RescanLimit](RescanLimit#RescanLimit), Up: [Link Keywords](Link-Keywords#Link-Keywords)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="SendNotifyMessages-1"></span>

#### 3.4.28 SendNotifyMessages

<span id="index-SendNotifyMessages"></span>

Syntax:  
`sendNotifyMessages <bool>`

Example:  
`sendNotifyMessages on`

If sendNotifyMessages is true, link will receive notification messages from areafix about link’s requests status, bad posts or deletion of subscribed area.

By default is off, i.e. do not send any notification messages.

This statement can only be repeated for different links.
