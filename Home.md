HPT 1.9 - Highly Portable Tosser
================================

<span id="SEC_Contents"></span>

Table of Contents
-----------------

-   <a href="Overview#Overview" id="toc-An-Overview-on-HPT">1 An Overview on HPT</a>
-   <a href="Installation#Installation" id="toc-Installation-Procedures-and-Release-Notes">2 Installation Procedures and Release Notes</a>
    -   <a href="Download#Download" id="toc-Download-the-Source-Code-_0026-Binary-Files">2.1 Download the Source Code &amp; Binary Files</a>
    -   <a href="Compiling#Compiling" id="toc-Compiling-the-Source-Code">2.2 Compiling the Source Code</a>
    -   <a href="Support#Support" id="toc-Support_002c-Contacting-the-Author_002c-Reporting-Bugs_002c-Contributing-Code">2.3 Support, Contacting the Author, Reporting Bugs, Contributing Code</a>
    -   <a href="Credits#Credits" id="toc-Credits-1">2.4 Credits</a>
-   <a href="Configuration-Reference#Configuration-Reference" id="toc-HPT-1_002e9-Configuration-Reference">3 HPT 1.9 Configuration Reference</a>
    -   <a href="Using-config#Using-config" id="toc-Using-config-1">3.1 Using config</a>
        -   <a href="Using-config#Predefined-config-variables" id="toc-Predefined-config-variables">3.1.1 Predefined config variables</a>
        -   <a href="Using-config#Statements-order" id="toc-Statements-order">3.1.2 Statements order</a>
    -   <a href="Keywords#Keywords" id="toc-General-Keywords">3.2 General Keywords</a>
        -   <a href="AddToSeen#AddToSeen" id="toc-AddToSeen-1">3.2.1 AddToSeen</a>
        -   <a href="AfterUnpack#AfterUnpack" id="toc-AfterUnpack-1">3.2.2 AfterUnpack</a>
        -   <a href="AreafixFromPkt#AreafixFromPkt" id="toc-AreafixFromPkt-1">3.2.3 AreafixFromPkt</a>
        -   <a href="AreasFileNameCase#AreasFileNameCase" id="toc-AreasFileNameCase-1">3.2.4 AreasFileNameCase</a>
        -   <a href="AutoPassive#AutoPassive" id="toc-AutoPassive-1">3.2.5 AutoPassive</a>
        -   <a href="BeforePack#BeforePack" id="toc-BeforePack-1">3.2.6 BeforePack</a>
        -   <a href="BundleNameStyle#BundleNameStyle" id="toc-BundleNameStyle-1">3.2.7 BundleNameStyle</a>
        -   <a href="DefArcmailSize#DefArcmailSize" id="toc-DefArcmailSize-1">3.2.8 DefArcmailSize</a>
        -   <a href="DisableTID#DisableTID" id="toc-DisableTID-1">3.2.9 DisableTID</a>
        -   <a href="DisablePID#DisablePID" id="toc-DisablePID-1">3.2.10 DisablePID</a>
        -   <a href="DisableKludgeRescanned#DisableKludgeRescanned" id="toc-DisableKludgeRescanned-1">3.2.11 DisableKludgeRescanned</a>
        -   <a href="IgnoreCapWord#IgnoreCapWord" id="toc-IgnoreCapWord-1">3.2.12 IgnoreCapWord</a>
        -   <a href="IgnoreSeen#IgnoreSeen" id="toc-IgnoreSeen-1">3.2.13 IgnoreSeen</a>
        -   <a href="KeepTrsFiles#KeepTrsFiles" id="toc-KeepTrsFiles-1">3.2.14 KeepTrsFiles</a>
        -   <a href="KeepTrsMail#KeepTrsMail" id="toc-KeepTrsMail-1">3.2.15 KeepTrsMail</a>
        -   <a href="KludgeAreaNetmail#KludgeAreaNetmail" id="toc-KludgeAreaNetmail-1">3.2.16 KludgeAreaNetmail</a>
        -   <a href="LinkWithImportLog#LinkWithImportLog" id="toc-LinkWithImportLog-1">3.2.17 LinkWithImportLog</a>
        -   <a href="NetmailFlag#NetmailFlag" id="toc-NetmailFlag-1">3.2.18 NetmailFlag</a>
        -   <a href="NoProcessBundles#NoProcessBundles" id="toc-NoProcessBundles-1">3.2.19 NoProcessBundles</a>
        -   <a href="Origin#Origin" id="toc-Origin-1">3.2.20 Origin</a>
        -   <a href="PackNetMailOnScan#PackNetMailOnScan" id="toc-PackNetMailOnScan-1">3.2.21 PackNetMailOnScan</a>
        -   <a href="ProcessPkt#ProcessPkt" id="toc-ProcessPkt-1">3.2.22 ProcessPkt</a>
        -   <a href="RecodeMsgBase#RecodeMsgBase" id="toc-RecodeMsgBase-1">3.2.23 RecodeMsgBase</a>
        -   <a href="Remap#Remap" id="toc-Remap-1">3.2.24 Remap</a>
        -   <a href="Route#Route" id="toc-Route-1">3.2.25 Route</a>
        -   <a href="RouteFile#RouteFile" id="toc-RouteFile-1">3.2.26 RouteFile</a>
        -   <a href="RouteMail#RouteMail" id="toc-RouteMail-1">3.2.27 RouteMail</a>
        -   <a href="SeparateBundles#SeparateBundles" id="toc-SeparateBundles-1">3.2.28 SeparateBundles</a>
        -   <a href="SetConsoleTitle#SetConsoleTitle" id="toc-SetConsoleTitle-1">3.2.29 SetConsoleTitle</a>
        -   <a href="SortEchoList#SortEchoList" id="toc-SortEchoList-1">3.2.30 SortEchoList</a>
        -   <a href="TearLine#TearLine" id="toc-TearLine-1">3.2.31 TearLine</a>
        -   <a href="TossingExt#TossingExt" id="toc-TossingExt-1">3.2.32 TossingExt</a>
    -   <a href="Files-and-Paths#Files-and-Paths" id="toc-Files-and-Paths-1">3.3 Files and Paths</a>
        -   <a href="AdvStatisticsFile#AdvStatisticsFile" id="toc-AdvStatisticsFile-1">3.3.1 AdvStatisticsFile</a>
        -   <a href="AreasMaxDupeAge#AreasMaxDupeAge" id="toc-AreasMaxDupeAge-1">3.3.2 AreasMaxDupeAge</a>
        -   <a href="DupeBaseType#DupeBaseType" id="toc-DupeBaseType-1">3.3.3 DupeBaseType</a>
        -   <a href="DupeHistoryDir#DupeHistoryDir" id="toc-DupeHistoryDir-1">3.3.4 DupeHistoryDir</a>
        -   <a href="EchoTossLog#EchoTossLog" id="toc-EchoTossLog-1">3.3.5 EchoTossLog</a>
        -   <a href="FileBoxesDir#FileBoxesDir" id="toc-FileBoxesDir-1">3.3.6 FileBoxesDir</a>
        -   <a href="HptPerlFile#HptPerlFile" id="toc-HptPerlFile-1">3.3.7 HptPerlFile</a>
        -   <a href="ImportLog#ImportLog" id="toc-ImportLog-1">3.3.8 ImportLog</a>
        -   <a href="Intab#Intab" id="toc-Intab-1">3.3.9 Intab</a>
        -   <a href="MinDiskFreeSpace#MinDiskFreeSpace" id="toc-MinDiskFreeSpace-1">3.3.10 MinDiskFreeSpace</a>
        -   <a href="MsgBaseDir#MsgBaseDir" id="toc-MsgBaseDir-1">3.3.11 MsgBaseDir</a>
        -   <a href="NotValidFileNameChars#NotValidFileNameChars" id="toc-NotValidFileNameChars-1">3.3.12 NotValidFileNameChars</a>
        -   <a href="Outtab#Outtab" id="toc-Outtab-1">3.3.13 Outtab</a>
        -   <a href="RulesDir#RulesDir" id="toc-RulesDir-1">3.3.14 RulesDir</a>
        -   <a href="StatLog#StatLog" id="toc-StatLog-1">3.3.15 StatLog</a>
        -   <a href="TempInbound#TempInbound" id="toc-TempInbound-1">3.3.16 TempInbound</a>
        -   <a href="TempOutbound#TempOutbound" id="toc-TempOutbound-1">3.3.17 TempOutbound</a>
    -   <a href="Link-Keywords#Link-Keywords" id="toc-Link-Keywords-1">3.4 Link Keywords</a>
        -   <a href="AdvancedAreafix#AdvancedAreafix" id="toc-AdvancedAreafix-1">3.4.1 AdvancedAreafix</a>
        -   <a href="AllowEmptyPktPwd#AllowEmptyPktPwd" id="toc-AllowEmptyPktPwd-1">3.4.2 AllowEmptyPktPwd</a>
        -   <a href="AllowPktAddrDiffer#AllowPktAddrDiffer" id="toc-AllowPktAddrDiffer-1">3.4.3 AllowPktAddrDiffer</a>
        -   <a href="AllowRemoteControl#AllowRemoteControl" id="toc-AllowRemoteControl-1">3.4.4 AllowRemoteControl</a>
        -   <a href="ArcmailSize#ArcmailSize" id="toc-ArcmailSize-1">3.4.5 ArcmailSize</a>
        -   <a href="ArcNetmail#ArcNetmail" id="toc-ArcNetmail-1">3.4.6 ArcNetmail</a>
        -   <a href="Areafix#Areafix" id="toc-Areafix-1">3.4.7 Areafix</a>
        -   <a href="AutoAreaCreateSubdirs#AutoAreaCreateSubdirs" id="toc-AutoAreaCreateSubdirs-1">3.4.8 AutoAreaCreateSubdirs</a>
        -   <a href="AutoPause#AutoPause" id="toc-AutoPause-1">3.4.9 AutoPause</a>
        -   <a href="AvailList#AvailList" id="toc-AvailList-1">3.4.10 AvailList</a>
        -   <a href="DailyBundles#DailyBundles" id="toc-DailyBundles-1">3.4.11 DailyBundles</a>
        -   <a href="DenyRescan#DenyRescan" id="toc-DenyRescan-1">3.4.12 DenyRescan</a>
        -   <a href="EchoMailFlavour#EchoMailFlavour" id="toc-EchoMailFlavour-1">3.4.13 EchoMailFlavour</a>
        -   <a href="Flavour#Flavour" id="toc-Flavour-1">3.4.14 Flavour</a>
        -   <a href="ForwardPkts#ForwardPkts" id="toc-ForwardPkts-1">3.4.15 ForwardPkts</a>
        -   <a href="FileBox#FileBox" id="toc-FileBox-1">3.4.16 FileBox</a>
        -   <a href="FileBoxAlways#FileBoxAlways" id="toc-FileBoxAlways-1">3.4.17 FileBoxAlways</a>
        -   <a href="LinkBundleNameStyle#LinkBundleNameStyle" id="toc-LinkBundleNameStyle-1">3.4.18 LinkBundleNameStyle</a>
        -   <a href="LinkGrp#LinkGrp" id="toc-LinkGrp-1">3.4.19 LinkGrp</a>
        -   <a href="LinkMsgBaseDir#LinkMsgBaseDir" id="toc-LinkMsgBaseDir-1">3.4.20 LinkMsgBaseDir</a>
        -   <a href="NetMailFlavour#NetMailFlavour" id="toc-NetMailFlavour-1">3.4.21 NetMailFlavour</a>
        -   <a href="NoRules#NoRules" id="toc-NoRules-1">3.4.22 NoRules</a>
        -   <a href="PackAka#PackAka" id="toc-PackAka-1">3.4.23 PackAka</a>
        -   <a href="PktSize#PktSize" id="toc-PktSize-1">3.4.24 PktSize</a>
        -   <a href="ReducedSeenBY#ReducedSeenBY" id="toc-ReducedSeenBY-1">3.4.25 ReducedSeenBY</a>
        -   <a href="RescanGrp#RescanGrp" id="toc-RescanGrp-1">3.4.26 RescanGrp</a>
        -   <a href="RescanLimit#RescanLimit" id="toc-RescanLimit-1">3.4.27 RescanLimit</a>
        -   <a href="SendNotifyMessages#SendNotifyMessages" id="toc-SendNotifyMessages-1">3.4.28 SendNotifyMessages</a>
        -   <a href="UnsubscribeOnAreaDelete#UnsubscribeOnAreaDelete" id="toc-UnsubscribeOnAreaDelete-1">3.4.29 UnsubscribeOnAreaDelete</a>
    -   <a href="Carbon-Copy#Carbon-Copy" id="toc-Carbon-Copy-1">3.5 Carbon Copy</a>
        -   <a href="CarbonAddr#CarbonAddr" id="toc-CarbonAddr-1">3.5.1 CarbonAddr</a>
        -   <a href="CarbonAndQuit#CarbonAndQuit" id="toc-CarbonAndQuit-1">3.5.2 CarbonAndQuit</a>
        -   <a href="CarbonCopy#CarbonCopy" id="toc-CarbonCopy-1">3.5.3 CarbonCopy</a>
        -   <a href="CarbonDelete#CarbonDelete" id="toc-CarbonDelete-1">3.5.4 CarbonDelete</a>
        -   <a href="CarbonExcludeFwdFrom#CarbonExcludeFwdFrom" id="toc-CarbonExcludeFwdFrom-1">3.5.5 CarbonExcludeFwdFrom</a>
        -   <a href="CarbonExtern#CarbonExtern" id="toc-CarbonExtern-1">3.5.6 CarbonExtern</a>
        -   <a href="CarbonFrom#CarbonFrom" id="toc-CarbonFrom-1">3.5.7 CarbonFrom</a>
        -   <a href="CarbonFromArea#CarbonFromArea" id="toc-CarbonFromArea-1">3.5.8 CarbonFromArea</a>
        -   <a href="CarbonGroups#CarbonGroups" id="toc-CarbonGroups-1">3.5.9 CarbonGroups</a>
        -   <a href="CarbonKeepSb#CarbonKeepSb" id="toc-CarbonKeepSb-1">3.5.10 CarbonKeepSb</a>
        -   <a href="CarbonKludge#CarbonKludge" id="toc-CarbonKludge-1">3.5.11 CarbonKludge</a>
        -   <a href="CarbonMove#CarbonMove" id="toc-CarbonMove-1">3.5.12 CarbonMove</a>
        -   <a href="CarbonOut#CarbonOut" id="toc-CarbonOut-1">3.5.13 CarbonOut</a>
        -   <a href="CarbonReason#CarbonReason" id="toc-CarbonReason-1">3.5.14 CarbonReason</a>
        -   <a href="CarbonRule#CarbonRule" id="toc-CarbonRule-1">3.5.15 CarbonRule</a>
        -   <a href="CarbonSubj#CarbonSubj" id="toc-CarbonSubj-1">3.5.16 CarbonSubj</a>
        -   <a href="CarbonText#CarbonText" id="toc-CarbonText-1">3.5.17 CarbonText</a>
        -   <a href="CarbonTo#CarbonTo" id="toc-CarbonTo-1">3.5.18 CarbonTo</a>
        -   <a href="ExcludePassthroughCarbon#ExcludePassthroughCarbon" id="toc-ExcludePassthroughCarbon-1">3.5.19 ExcludePassthroughCarbon</a>
        -   <a href="NetmailExtern#NetmailExtern" id="toc-NetmailExtern-1">3.5.20 NetmailExtern</a>
-   <a href="Advanced-Concepts#Advanced-Concepts" id="toc-Advanced-Concepts-in-HPT">4 Advanced Concepts in HPT</a>
    -   <a href="Exit#Exit" id="toc-HPT-Exit-Codes">4.1 HPT Exit Codes</a>
    -   <a href="Suffixes#Suffixes" id="toc-Renaming-Suffixes-For-Pkt-Files">4.2 Renaming Suffixes For Pkt Files</a>
    -   <a href="Netmail#Netmail" id="toc-Defining-Several-Netmail-Areas-For-Several-Users">4.3 Defining Several Netmail Areas For Several Users</a>
    -   <a href="ZoneGating#ZoneGating" id="toc-How-Zone-Gating-works-for-echomail-and-what-seen_002dbys-is-stripped">4.4 How Zone Gating works for echomail and what seen-bys is stripped</a>
    -   <a href="Perl-support#Perl-support" id="toc-Perl-support-in-HPT">4.5 Perl support in HPT</a>
    -   <a href="Remote-control#Remote-control" id="toc-How-remote-control-using-Areafix-works">4.6 How remote control using Areafix works</a>
-   <a href="Keyword-Index#Keyword-Index" id="toc-Configuration-File-Keyword-Index">Appendix A Configuration File Keyword Index</a>

<span id="Top"></span>

Next: [Overview](Overview#Overview), Previous: [(dir)](../dir/index), Up: [(dir)](../dir/index)   \[[Contents](#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="HPT"></span>

HPT
===

This document describes HPT 1.9, a Fidonet Message Tosser for OS/2, Windows, BeOS and Unix.

HPT is based on FIDOCONFIG library, so read documentation of FIDOCONFIG about location of config file, keywords ideology and about majority of the keywords, See [Fidoconfig Manual](../fidoconfig/index#Top) in Fidoconfig manual.

|                                                                                    |     |                                        |
|------------------------------------------------------------------------------------|-----|----------------------------------------|
| • [Overview](Overview#Overview):                                              |     | What is HPT?                           |
| • [Installation](Installation#Installation):                                  |     | Installation. *Read this!*             |
| • [Configuration Reference](Configuration-Reference#Configuration-Reference): |     | Explanation of the configuration file. |
| • [Advanced Concepts](Advanced-Concepts#Advanced-Concepts):                   |     | Advanced features and concepts.        |
| • [Keyword Index](Keyword-Index#Keyword-Index):                               |     | Configuration File Keywords Index      |

------------------------------------------------------------------------

Next: [Overview](Overview#Overview), Previous: [(dir)](../dir/index), Up: [(dir)](../dir/index)   \[[Contents](#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]
