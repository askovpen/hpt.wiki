<span id="RulesDir"></span>

Next: [StatLog](StatLog.md#StatLog), Previous: [Outtab](Outtab.md#Outtab), Up: [Files and Paths](Files-and-Paths.md#Files-and-Paths)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="RulesDir-1"></span>

#### 3.3.14 RulesDir

<span id="index-RulesDir"></span>

Syntax:  
`rulesdir <path>`

Example:  
`rulesdir /home/ftn/rules`

This statement specifies where areafix searches for files with echoarea rules which are sent to link via netmail when link is subscribed to areas. File name is the same as message base file with trailing ".rul" (and consistently .ru1-.ru9 files with additional information). Areaname is used when no message base file is set. See also `NoRules` statement to avoid areafix from sending rules to link.

This statement cannot be repeated.
