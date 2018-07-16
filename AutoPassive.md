<span id="AutoPassive"></span>

Next: [BeforePack](BeforePack#BeforePack), Previous: [AreasFileNameCase](AreasFileNameCase#AreasFileNameCase), Up: [Keywords](Keywords#Keywords)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="AutoPassive-1"></span>

#### 3.2.5 AutoPassive

<span id="index-AutoPassive"></span>

Syntax:  
`autopassive <bool>`

Example:  
`autopassive`

If this statement is defined HPT will check for old bundles in every run. Fileboxes are not checked. Links, for which there are bundles that are at least "[AutoPause](AutoPause#AutoPause)" days old, will be paused. It stops exporting echomail for them. If [AutoPause](AutoPause#AutoPause) is not defined or is equal to 0 for a link then AutoPassive is ignored for this link. If AutoPassive is not defined then [AutoPause](AutoPause#AutoPause) is ignored for all links.

The paused link is unsubscribed from the areas which are passthrough with no downlinks besides him (see -def in [EchoArea](../fidoconfig/EchoArea#EchoArea) in fidoconfig to make it work) AND which are allowed to be paused (see -pause, -paused, -noautoareapause, -autoareapause in [EchoArea](../fidoconfig/EchoArea#EchoArea) in fidoconfig and [AutoAreaPause](../fidoconfig/AutoAreaPause#AutoAreaPause) in fidoconfig). An unsubscribe request is sent to the uplink for those areas. Note that this feature is unavailable when using %PAUSE Areafix command.

By using "hpt pause" command-line parameter instead of defining AutoPassive in the configuration file, you can do the check for old bundles and all the rest of the functionality of AutoPassive only once.

This statement cannot be repeated.

See also [AutoPause](AutoPause#AutoPause) and [Pause](../fidoconfig/Pause#Pause) in fidoconfig sections.
