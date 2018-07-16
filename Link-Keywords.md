<span id="Link-Keywords"></span>

Next: [Carbon Copy](Carbon-Copy.md#Carbon-Copy), Previous: [Files and Paths](Files-and-Paths.md#Files-and-Paths), Up: [Configuration Reference](Configuration-Reference.md#Configuration-Reference)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="Link-Keywords-1"></span>

### 3.4 Link Keywords

|                                                                                    |     |                                                          |
|------------------------------------------------------------------------------------|-----|----------------------------------------------------------|
| • [AdvancedAreafix](AdvancedAreafix.md#AdvancedAreafix):                         |     | advanced areafix                                         |
| • [AllowEmptyPktPwd](AllowEmptyPktPwd.md#AllowEmptyPktPwd):                      |     | allow empty packet passwords                             |
| • [AllowPktAddrDiffer](AllowPktAddrDiffer.md#AllowPktAddrDiffer):                |     | allow addresses in PKT and MSG differ for areafix req.   |
| • [AllowRemoteControl](AllowRemoteControl.md#AllowRemoteControl):                |     | allow remote control using areafix                       |
| • [ArcmailSize](ArcmailSize.md#ArcmailSize):                                     |     | size of arcmail bundle                                   |
| • [ArcNetmail](ArcNetmail.md#ArcNetmail):                                        |     | pack netmail for this link into arcmail bundles          |
| • [Areafix](Areafix.md#Areafix):                                                 |     | areafix access for this link                             |
| • [AutoAreaCreateSubdirs](AutoAreaCreateSubdirs.md#AutoAreaCreateSubdirs):       |     | create structured or flat message base?                  |
| • [AutoPause](AutoPause.md#AutoPause):                                           |     | stop export mail for this link after xx days             |
| • [AvailList](AvailList.md#AvailList):                                           |     | specify variant for reply to %avail                      |
| • [DailyBundles](DailyBundles.md#DailyBundles):                                  |     | start a new arcmail bundle for the link each day         |
| • [DenyRescan](DenyRescan.md#DenyRescan):                                        |     | deny rescan of areas                                     |
| • [EchoMailFlavour](EchoMailFlavour.md#EchoMailFlavour):                         |     | flavour for outgoing echomail                            |
| • [Flavour](Flavour.md#Flavour):                                                 |     | flavour for netmail, echomail and fileechoes             |
| • [ForwardPkts](ForwardPkts.md#ForwardPkts):                                     |     | shall we forward inbound packets for this node?          |
| • [FileBox](FileBox.md#FileBox):                                                 |     | filebox directory                                        |
| • [FileBoxAlways](FileBoxAlways.md#FileBoxAlways):                               |     | pack to filebox even if link is not busy                 |
| • [LinkBundleNameStyle](LinkBundleNameStyle.md#LinkBundleNameStyle):             |     | style of filenames of arcmail bundles for link           |
| • [LinkGrp](LinkGrp.md#LinkGrp):                                                 |     | main group for the link                                  |
| • [LinkMsgBaseDir](LinkMsgBaseDir.md#LinkMsgBaseDir):                            |     | base directory of areas for link                         |
| • [NetMailFlavour](NetMailFlavour.md#NetMailFlavour):                            |     | flavour for outgoing netmail                             |
| • [NoRules](NoRules.md#NoRules):                                                 |     | don’t send area rules to link on subscription            |
| • [PackAka](PackAka.md#PackAka):                                                 |     |                                                          |
| • [PktSize](PktSize.md#PktSize):                                                 |     | max size of pkt in arcmail bundle                        |
| • [ReducedSeenBY](ReducedSeenBY.md#ReducedSeenBY):                               |     | reduced seen-by mode (FSC-0093)                          |
| • [RescanGrp](RescanGrp.md#RescanGrp):                                           |     | groups that `denyRescan` token applies to                |
| • [RescanLimit](RescanLimit.md#RescanLimit):                                     |     | limit max number of messages sent by rescan              |
| • [SendNotifyMessages](SendNotifyMessages.md#SendNotifyMessages):                |     | send messages about query changes, bad posts and so on   |
| • [UnsubscribeOnAreaDelete](UnsubscribeOnAreaDelete.md#UnsubscribeOnAreaDelete): |     | send unsubscribe request when subscribed area is deleted |

[AreafixReportsAttr](../fidoconfig/AreafixReportsAttr.md#AreafixReportsAttr) in fidoconfig:: set flags to areafix reports for the link

HPT is based on FIDOCONFIG library, so read documentation of FIDOCONFIG about location of config file, keywords ideology and about majority of the keywords, See [Fidoconfig Manual](../fidoconfig/index.md#Top) in Fidoconfig manual.

------------------------------------------------------------------------

Next: [Carbon Copy](Carbon-Copy.md#Carbon-Copy), Previous: [Files and Paths](Files-and-Paths.md#Files-and-Paths), Up: [Configuration Reference](Configuration-Reference.md#Configuration-Reference)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]
