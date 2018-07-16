<span id="RescanGrp"></span>

Next: [RescanLimit](RescanLimit.md#RescanLimit), Previous: [ReducedSeenBY](ReducedSeenBY.md#ReducedSeenBY), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="RescanGrp-1"></span>

#### 3.4.26 RescanGrp

<span id="index-RescanGrp"></span>

Syntax:  
`RescanGrp <string>[,<string>...]`

Example:  
`RescanGrp A,B,C,Local`

If defined, `denyRescan` token applies to specified area groups only, while other area groups are applied with the opposite value.

Example:

There are areas with the groups A, B, C and D in config. The following table demonstrates how combination of options allows you to specify different rights for link.

denyRescan off  
All area groups are allowed to rescan.

denyRescan on  
All area groups are denied to rescan.

denyRescan off, rescanGrp A,B  
Area groups A and B are allowed to rescan, while C and D are denied.

denyRescan on, rescanGrp A,B  
Area groups A and B are denied to rescan, while C and D are allowed.

This statement can only be repeated for different links.
