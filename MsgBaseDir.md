<span id="MsgBaseDir"></span>

Next: [NotValidFileNameChars](NotValidFileNameChars#NotValidFileNameChars), Previous: [MinDiskFreeSpace](MinDiskFreeSpace#MinDiskFreeSpace), Up: [Files and Paths](Files-and-Paths#Files-and-Paths)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="MsgBaseDir-1"></span>

#### 3.3.11 MsgBaseDir

<span id="index-MsgBaseDir"></span>

Syntax:  
`msgBaseDir <path>`

Example:  
`msgBaseDir /var/spool/fido/msgb`

This command specifies the path where msgBases of autocreated areas are stored. For example: if an area called `LINUX.GER` was autocreated and the msgBaseDir is `/var/spool/fido/msgb` the resulting msgBaseName is

``` example
/var/spool/fido/msgb/linux.ger.sqd
```

If you specify the msgbasedir as PASSTHROUGH, the areas will be created as passthrough areas.

This statement cannot be repeated.

See [LinkMsgBaseDir](LinkMsgBaseDir#LinkMsgBaseDir).
