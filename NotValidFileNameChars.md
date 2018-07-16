<span id="NotValidFileNameChars"></span>

Next: [Outtab](Outtab#Outtab), Previous: [MsgBaseDir](MsgBaseDir#MsgBaseDir), Up: [Files and Paths](Files-and-Paths#Files-and-Paths)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="NotValidFileNameChars-1"></span>

#### 3.3.12 NotValidFileNameChars

<span id="index-NotValidFileNameChars"></span>

Syntax:  
`NotValidFileNameChars <string>`

Example:  
`NotValidFileNameChars :;<>=*?\/`

This characters in message and dupebase filenames will be replaced with %hex analogs. If not defined, default string used: "\*/:;&lt;=&gt;?\\|%‘’&+

This statement cannot be repeated.
