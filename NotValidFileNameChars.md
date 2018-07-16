<span id="NotValidFileNameChars"></span>

Next: [Outtab](Outtab.md#Outtab), Previous: [MsgBaseDir](MsgBaseDir.md#MsgBaseDir), Up: [Files and Paths](Files-and-Paths.md#Files-and-Paths)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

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
