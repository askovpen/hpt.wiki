<span id="AutoPause"></span>

Next: [AvailList](AvailList.md#AvailList), Previous: [AutoAreaCreateSubdirs](AutoAreaCreateSubdirs.md#AutoAreaCreateSubdirs), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="AutoPause-1"></span>

#### 3.4.9 AutoPause

<span id="index-AutoPause"></span>

Syntax:  
`autopause <integer>`

Example:  
`autopause 10`

AutoPause sets the number of days after which HPT will stop exporting echomail for the link if he has not fetched his echomail for this period of time. [AutoPassive](AutoPassive.md#AutoPassive) should be defined for AutoPause to take effect.

Technically, if you define "autopause 10" for a link then HPT looks for 10 (or more) days old files that are listed to be sent for this link in the .?lo files with ‘\#’ or ‘^’ prefixes and reside in the outbound directory. If at least one such file exists, exporting echomail for the link is paused.

This statement can only be repeated for different links.

See also [AutoPassive](AutoPassive.md#AutoPassive) and [Pause](../fidoconfig/Pause.md#Pause) in fidoconfig sections.
