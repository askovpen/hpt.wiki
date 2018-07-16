<span id="LinkWithImportLog"></span>

Next: [NetmailFlag](NetmailFlag#NetmailFlag), Previous: [KludgeAreaNetmail](KludgeAreaNetmail#KludgeAreaNetmail), Up: [Keywords](Keywords#Keywords)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="LinkWithImportLog-1"></span>

#### 3.2.17 LinkWithImportLog

<span id="index-LinkWithImportLog"></span>

Syntax:  
`linkWithImportLog <yes | no | kill>`

Example:  
`linkWithImportLog yes`

This statement specifies if the importlog-file should be used to determine which echomail areas need to be linked.

yes  
importlog-file will be read. areas which are in importlog, will be linked. the importlog-file will not be erased.

kill  
like yes, but the importlog-file will be killed after using it.

no  
DEFAULT. all areas will be linked.

This statement cannot be repeated.
