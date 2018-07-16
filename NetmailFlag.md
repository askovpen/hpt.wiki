<span id="NetmailFlag"></span>

Next: [NoProcessBundles](NoProcessBundles.md#NoProcessBundles), Previous: [LinkWithImportLog](LinkWithImportLog.md#LinkWithImportLog), Up: [Keywords](Keywords.md#Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="NetmailFlag-1"></span>

#### 3.2.18 NetmailFlag

<span id="index-NetmailFlag"></span>

Syntax:  
`netmailFlag <file>`

Example:  
`netmailFlag /etc/ftn/flags/netmail`

Create file-flag after unpacking netmail msg. This feature can be used for execute netmail trackers after tossing.

This file also created after scannig `NetmailArea` without route definition. Scanning is stopped but file-flag created for netmail tracker.

This statement cannot be repeated.
