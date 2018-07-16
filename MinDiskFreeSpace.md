<span id="MinDiskFreeSpace"></span>

Next: [MsgBaseDir](MsgBaseDir#MsgBaseDir), Previous: [Intab](Intab#Intab), Up: [Files and Paths](Files-and-Paths#Files-and-Paths)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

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
