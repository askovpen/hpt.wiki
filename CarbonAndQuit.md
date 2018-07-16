<span id="CarbonAndQuit"></span>

Next: [CarbonCopy](CarbonCopy.md#CarbonCopy), Previous: [CarbonAddr](CarbonAddr.md#CarbonAddr), Up: [Carbon Copy](Carbon-Copy.md#Carbon-Copy)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="CarbonAndQuit-1"></span>

#### 3.5.2 CarbonAndQuit

<span id="index-CarbonAndQuit"></span>

Syntax:  
`carbonAndQuit <bool>`

Example:  
`carbonAndQuit`

By default one message can be processed by Carbon Copy several times. For example: you set CarbonTo "max" to echoarea MY.MAIL and CarbonSubj "beer" to echoarea MY.PLEASURE :-) And message to "max" with this subject line carbons to each `EchoArea`.

If you turn on `CarbonAndQuit` message will be copyed to MY.MAIL only.

It is however possible to override this setting, by putting an ’\*’ before the action:

``` example
     CarbonCopy *my.mail
     CarbonMove *my.mail
     CarbonExtern *<command line>
```

This ’\*’ does not work for CarbonDelete of course.

This statement cannot be repeated.
