<span id="Outtab"></span>

Next: [RulesDir](RulesDir#RulesDir), Previous: [NotValidFileNameChars](NotValidFileNameChars#NotValidFileNameChars), Up: [Files and Paths](Files-and-Paths#Files-and-Paths)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="Outtab-1"></span>

#### 3.3.13 Outtab

<span id="index-Outtab"></span>

Syntax:  
`outtab <file>`

Example:  
`outtab /var/spool/fido/recode/outkoi8alt`

This statement specifies the file which should be used to recode the characters of the outgoing messages from internal to transport charset. It is useful in russia. If you do not use this statement no recoding will be done.

This statement cannot be repeated.
