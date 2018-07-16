<span id="FileBox"></span>

Next: [FileBoxAlways](FileBoxAlways.md#FileBoxAlways), Previous: [ForwardPkts](ForwardPkts.md#ForwardPkts), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="FileBox-1"></span>

#### 3.4.16 FileBox

<span id="index-FileBox"></span>

Syntax:  
`FileBox <directory>`

Example:  
`FileBox boxes/2.5021.19.1`

This statement defines directory where outgoing files for link would be putten instead of putting them in `Outbound` tree. See also `FileBoxAlways` for details.

Currently hpt can put only echomail into fileBoxes.

This statement can only be repeated for different links.
