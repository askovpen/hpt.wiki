<span id="Intab"></span>

Next: [MinDiskFreeSpace](MinDiskFreeSpace.md#MinDiskFreeSpace), Previous: [ImportLog](ImportLog.md#ImportLog), Up: [Files and Paths](Files-and-Paths.md#Files-and-Paths)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="Intab-1"></span>

#### 3.3.9 Intab

<span id="index-Intab"></span>

Syntax:  
`intab <file>`

Example:  
`intab /var/spool/fido/recode/outaltkoi8`

This statement specifies the file which should be used to recode the characters of the incoming messages from transport to internal charset. It is useful in russia. If you do not use this statement no recoding will be done.

This statement cannot be repeated.
