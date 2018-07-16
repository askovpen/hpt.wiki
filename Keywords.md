<span id="Keywords"></span>

Next: [Files and Paths](Files-and-Paths.md#Files-and-Paths), Previous: [Using config](Using-config.md#Using-config), Up: [Configuration Reference](Configuration-Reference.md#Configuration-Reference)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="General-Keywords"></span>

### 3.2 General Keywords

HPT is based on FIDOCONFIG library, so read documentation of FIDOCONFIG about location of config file, keywords ideology and about majority of the keywords, See [Fidoconfig Manual](../fidoconfig/index.md#Top) in Fidoconfig manual.

|                                                                                 |     |                                                   |
|---------------------------------------------------------------------------------|-----|---------------------------------------------------|
| • [AddToSeen](AddToSeen.md#AddToSeen):                                        |     | add addr to seen-by’s                             |
| • [AfterUnpack](AfterUnpack.md#AfterUnpack):                                  |     | execute string after unpack arcmail bundles       |
| • [AreafixFromPkt](AreafixFromPkt.md#AreafixFromPkt):                         |     | process areafix requests on the fly               |
| • [AreasFileNameCase](AreasFileNameCase.md#AreasFileNameCase):                |     | case of filenames of autocreated areas            |
| • [AutoPassive](AutoPassive.md#AutoPassive):                                  |     | set pause for links who don’t poll our system     |
| • [BeforePack](BeforePack.md#BeforePack):                                     |     | execute string before pack pkt files              |
| • [BundleNameStyle](BundleNameStyle.md#BundleNameStyle):                      |     | style of filenames of arcmail bundles             |
| • [DefArcmailSize](DefArcmailSize.md#DefArcmailSize):                         |     | default size for arcmail bundle                   |
| • [DisableTID](DisableTID.md#DisableTID):                                     |     | disable adding TID to messages                    |
| • [DisablePID](DisablePID.md#DisablePID):                                     |     | disable adding PID to messages                    |
| • [DisableKludgeRescanned](DisableKludgeRescanned.md#DisableKludgeRescanned): |     | disable adding kludge @RESCANNED to messages      |
| • [IgnoreCapWord](IgnoreCapWord.md#IgnoreCapWord):                            |     | ignore Capability Word in pkt files               |
| • [IgnoreSeen](IgnoreSeen.md#IgnoreSeen):                                     |     | ignore SEEN-BYs and pack mail for link            |
| • [KeepTrsFiles](KeepTrsFiles.md#KeepTrsFiles):                               |     | keep transit files                                |
| • [KeepTrsMail](KeepTrsMail.md#KeepTrsMail):                                  |     | keep transit netmail messages                     |
| • [KludgeAreaNetmail](KludgeAreaNetmail.md#KludgeAreaNetmail):                |     | how to process netmail with kludge "AREA:NETMAIL" |
| • [LinkWithImportLog](LinkWithImportLog.md#LinkWithImportLog):                |     | list of areas only which should be linked         |
| • [NetmailFlag](NetmailFlag.md#NetmailFlag):                                  |     | create flag after unpacking netmail msg           |
| • [NoProcessBundles](NoProcessBundles.md#NoProcessBundles):                   |     | no unpack arcmail bundles                         |
| • [Origin](Origin.md#Origin):                                                 |     | add specified origin to hpt messages              |
| • [PackNetMailOnScan](PackNetMailOnScan.md#PackNetMailOnScan):                |     | pack netmail found in EchoTossLog file when scan  |
| • [ProcessPkt](ProcessPkt.md#ProcessPkt):                                     |     | execute string before tossing pkts                |
| • [RecodeMsgBase](RecodeMsgBase.md#RecodeMsgBase):                            |     | allow recoding of message base                    |
| • [Remap](Remap.md#Remap):                                                    |     | remap mail to other address                       |
| • [Route](Route.md#Route):                                                    |     | routing of netmails                               |
| • [RouteFile](RouteFile.md#RouteFile):                                        |     | routing of netmails with file attached            |
| • [RouteMail](RouteMail.md#RouteMail):                                        |     | routing of netmails without file attached         |
| • [SeparateBundles](SeparateBundles.md#SeparateBundles):                      |     | move echomail for each link to his own directory  |
| • [SetConsoleTitle](SetConsoleTitle.md#SetConsoleTitle):                      |     | schange conesole title under win32                |
| • [SortEchoList](SortEchoList.md#SortEchoList):                               |     | echolist sort mode                                |
| • [TearLine](TearLine.md#TearLine):                                           |     | add specified tearline to hpt messages            |
| • [TossingExt](TossingExt.md#TossingExt):                                     |     | extension of mail files while tossing             |

------------------------------------------------------------------------

Next: [Files and Paths](Files-and-Paths.md#Files-and-Paths), Previous: [Using config](Using-config.md#Using-config), Up: [Configuration Reference](Configuration-Reference.md#Configuration-Reference)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]
