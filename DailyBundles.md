<span id="DailyBundles"></span>

Next: [DenyRescan](DenyRescan#DenyRescan), Previous: [AvailList](AvailList#AvailList), Up: [Link Keywords](Link-Keywords#Link-Keywords)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="DailyBundles-1"></span>

#### 3.4.11 DailyBundles

<span id="index-DailyBundles"></span>

Syntax:  
`dailyBundles <bool>`

Example:  
`dailyBundles`

If DailyBundles is off, hpt will use existing arcmail bundles to add packets for this link, even if they were created in the previous days. If DailyBundles is set, a new arcmail bundle for the link will be started when the new day begins.

This statement can only be repeated for different links.
