<span id="MinDiskFreeSpace"></span>

Next: [MsgBaseDir](MsgBaseDir.md#MsgBaseDir), Previous: [Intab](Intab.md#Intab), Up: [Files and Paths](Files-and-Paths.md#Files-and-Paths)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="MinDiskFreeSpace-1"></span>

#### 3.3.10 MinDiskFreeSpace

<span id="index-MinDiskFreeSpace"></span>

Syntax:  
`MinDiskFreeSpace <integer>`

Example:  
`MinDiskFreeSpace 10`

This is the minimum disk free space in MB to run HPT. The following directories are checked: `TempInbound`, `MsgBaseDir`, `LinkMsgBaseDir`s.

The default value is 10.

This statement cannot be repeated.
