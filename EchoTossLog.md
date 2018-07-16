<span id="EchoTossLog"></span>

Next: [FileBoxesDir](FileBoxesDir.md#FileBoxesDir), Previous: [DupeHistoryDir](DupeHistoryDir.md#DupeHistoryDir), Up: [Files and Paths](Files-and-Paths.md#Files-and-Paths)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="EchoTossLog-1"></span>

#### 3.3.5 EchoTossLog

<span id="index-EchoTossLog"></span>

Syntax:  
`echotosslog <file>`

Example:  
`echotosslog /var/spool/fido/echotoss.log`

This statement specifies the file which is filled by a message editor or "hpt post" with the names of the areas where new netmails or echomails have been entered. Each line contains one areaname. When "hpt scan" is invoked, only echomail areas listed in this file will be scanned, when we start "hpt pack" - the same is for netmail areas. If area was processed, its name is removed from echotosslog file. When hpt has finished processing all listed areas and this file became empty, it is removed, otherwise kept for futher processing (maybe by other programs). If this file is not found - all areas will be scanned (depending on value of PackNetMailOnScan). See [PackNetMailOnScan](PackNetMailOnScan.md#PackNetMailOnScan), but if ’-f’ command line flag specified, scanning will stop. Filename after -f is optional. If it is not set, value of EchoTossLogFile will be taken from config, and from command line otherwise. If scanning from EchoTossLogFile did not make any area scanning, all areas will be processed (depending on ’scan’ or ’pack’ mode)

This statement cannot be repeated.
