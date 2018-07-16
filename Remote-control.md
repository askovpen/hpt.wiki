<span id="Remote-control"></span>

Previous: [Perl support](Perl-support.md#Perl-support), Up: [Advanced Concepts](Advanced-Concepts.md#Advanced-Concepts)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="How-remote-control-using-Areafix-works"></span>

### 4.6 How remote control using Areafix works

You can remotely control and change other links’ subscription and options using Areafix. Remote control will not give you full access on your system, but will help you (or your cosysop) with some most common tasks.

Some terms first.

Controlling link is a link that exercise remote control. He should be defined in config and should have allowRemoteControl token set to "on".

Controlled link is a link whose subscription and options are controlled. He should be defined in config too.

Controlling link is allowed to send "%from &lt;addr&gt;" command to Areafix, where &lt;addr&gt; is an address of controlled link. All the next commands till the end of message or till the next "%from" command will be executed as if the message came from controlled link. All the reports will be sent to controlling link. There can be as much "%from" commands in message as you like. If there was an error while processing "%from" command (for example, address was not specified in "%from" command), message processing will be stopped and controlling link will receive notification message.

Example of Areafix message:

``` example
%from 2:450/210.1       <-- all next actions will be made with 2:450/210.1
+ru.husky               <-- subscribe to ru.husky
%areafixpwd testpwd     <-- change areafix password to 'testpwd'
%from 2:450/210.5       <-- all next actions will be made with 2:450/210.5
-bel.sysop              <-- unsubscribe from bel.sysop
%linked                 <-- send list of linked areas
```

As this function allows remote control of other links’ subscription and options without knowing their areafix passwords, you should enable allowRemoteControl token only for yourself or your cosysop.

------------------------------------------------------------------------

Previous: [Perl support](Perl-support.md#Perl-support), Up: [Advanced Concepts](Advanced-Concepts.md#Advanced-Concepts)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]
