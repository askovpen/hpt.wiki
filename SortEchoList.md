<span id="SortEchoList"></span>

Next: [TearLine](TearLine.md#TearLine), Previous: [SetConsoleTitle](SetConsoleTitle.md#SetConsoleTitle), Up: [Keywords](Keywords.md#Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="SortEchoList-1"></span>

#### 3.2.30 SortEchoList

<span id="index-SortEchoList"></span>

Syntax:  
`SortEchoList none|name|group|group,name`

Example:  
`SortEchoList name`

This keyword determines sorting mode for echolist (%LIST, %QUERY, etc):

`none`  
unsorted (order as presents in config file)

`name`  
sort by name

`group`  
sort by group (-g in echoArea) only

`group,name`  
sort by group and name.

When sorting is carried out by group, group descriptions (see grpDesc keyword) are printed before groups’ areas.

By default echolist is sorted by name.

This statement cannot be repeated.
