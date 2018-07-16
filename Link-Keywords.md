<span id="Link-Keywords"></span>

Next: [Carbon Copy](Carbon-Copy#Carbon-Copy), Previous: [Files and Paths](Files-and-Paths#Files-and-Paths), Up: [Configuration Reference](Configuration-Reference#Configuration-Reference)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="Link-Keywords-1"></span>

### 3.4 Link Keywords

|                                                                                    |     |                                                          |
|------------------------------------------------------------------------------------|-----|----------------------------------------------------------|
| • [AdvancedAreafix](AdvancedAreafix#AdvancedAreafix):                         |     | advanced areafix                                         |
| • [AllowEmptyPktPwd](AllowEmptyPktPwd#AllowEmptyPktPwd):                      |     | allow empty packet passwords                             |
| • [AllowPktAddrDiffer](AllowPktAddrDiffer#AllowPktAddrDiffer):                |     | allow addresses in PKT and MSG differ for areafix req.   |
| • [AllowRemoteControl](AllowRemoteControl#AllowRemoteControl):                |     | allow remote control using areafix                       |
| • [ArcmailSize](ArcmailSize#ArcmailSize):                                     |     | size of arcmail bundle                                   |
| • [ArcNetmail](ArcNetmail#ArcNetmail):                                        |     | pack netmail for this link into arcmail bundles          |
| • [Areafix](Areafix#Areafix):                                                 |     | areafix access for this link                             |
| • [AutoAreaCreateSubdirs](AutoAreaCreateSubdirs#AutoAreaCreateSubdirs):       |     | create structured or flat message base?                  |
| • [AutoPause](AutoPause#AutoPause):                                           |     | stop export mail for this link after xx days             |
| • [AvailList](AvailList#AvailList):                                           |     | specify variant for reply to %avail                      |
| • [DailyBundles](DailyBundles#DailyBundles):                                  |     | start a new arcmail bundle for the link each day         |
| • [DenyRescan](DenyRescan#DenyRescan):                                        |     | deny rescan of areas                                     |
| • [EchoMailFlavour](EchoMailFlavour#EchoMailFlavour):                         |     | flavour for outgoing echomail                            |
| • [Flavour](Flavour#Flavour):                                                 |     | flavour for netmail, echomail and fileechoes             |
| • [ForwardPkts](ForwardPkts#ForwardPkts):                                     |     | shall we forward inbound packets for this node?          |
| • [FileBox](FileBox#FileBox):                                                 |     | filebox directory                                        |
| • [FileBoxAlways](FileBoxAlways#FileBoxAlways):                               |     | pack to filebox even if link is not busy                 |
| • [LinkBundleNameStyle](LinkBundleNameStyle#LinkBundleNameStyle):             |     | style of filenames of arcmail bundles for link           |
| • [LinkGrp](LinkGrp#LinkGrp):                                                 |     | main group for the link                                  |
| • [LinkMsgBaseDir](LinkMsgBaseDir#LinkMsgBaseDir):                            |     | base directory of areas for link                         |
| • [NetMailFlavour](NetMailFlavour#NetMailFlavour):                            |     | flavour for outgoing netmail                             |
| • [NoRules](NoRules#NoRules):                                                 |     | don’t send area rules to link on subscription            |
| • [PackAka](PackAka#PackAka):                                                 |     |                                                          |
| • [PktSize](PktSize#PktSize):                                                 |     | max size of pkt in arcmail bundle                        |
| • [ReducedSeenBY](ReducedSeenBY#ReducedSeenBY):                               |     | reduced seen-by mode (FSC-0093)                          |
| • [RescanGrp](RescanGrp#RescanGrp):                                           |     | groups that `denyRescan` token applies to                |
| • [RescanLimit](RescanLimit#RescanLimit):                                     |     | limit max number of messages sent by rescan              |
| • [SendNotifyMessages](SendNotifyMessages#SendNotifyMessages):                |     | send messages about query changes, bad posts and so on   |
| • [UnsubscribeOnAreaDelete](UnsubscribeOnAreaDelete#UnsubscribeOnAreaDelete): |     | send unsubscribe request when subscribed area is deleted |

[AreafixReportsAttr](../fidoconfig/AreafixReportsAttr#AreafixReportsAttr) in fidoconfig:: set flags to areafix reports for the link

HPT is based on FIDOCONFIG library, so read documentation of FIDOCONFIG about location of config file, keywords ideology and about majority of the keywords, See [Fidoconfig Manual](../fidoconfig/index#Top) in Fidoconfig manual.

------------------------------------------------------------------------

Next: [Carbon Copy](Carbon-Copy#Carbon-Copy), Previous: [Files and Paths](Files-and-Paths#Files-and-Paths), Up: [Configuration Reference](Configuration-Reference#Configuration-Reference)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]
