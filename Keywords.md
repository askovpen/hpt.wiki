<span id="Keywords"></span>

Next: [Files and Paths](Files-and-Paths#Files-and-Paths), Previous: [Using config](Using-config#Using-config), Up: [Configuration Reference](Configuration-Reference#Configuration-Reference)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="General-Keywords"></span>

### 3.2 General Keywords

HPT is based on FIDOCONFIG library, so read documentation of FIDOCONFIG about location of config file, keywords ideology and about majority of the keywords, See [Fidoconfig Manual](../fidoconfig/index#Top) in Fidoconfig manual.

|                                                                                 |     |                                                   |
|---------------------------------------------------------------------------------|-----|---------------------------------------------------|
| • [AddToSeen](AddToSeen#AddToSeen):                                        |     | add addr to seen-by’s                             |
| • [AfterUnpack](AfterUnpack#AfterUnpack):                                  |     | execute string after unpack arcmail bundles       |
| • [AreafixFromPkt](AreafixFromPkt#AreafixFromPkt):                         |     | process areafix requests on the fly               |
| • [AreasFileNameCase](AreasFileNameCase#AreasFileNameCase):                |     | case of filenames of autocreated areas            |
| • [AutoPassive](AutoPassive#AutoPassive):                                  |     | set pause for links who don’t poll our system     |
| • [BeforePack](BeforePack#BeforePack):                                     |     | execute string before pack pkt files              |
| • [BundleNameStyle](BundleNameStyle#BundleNameStyle):                      |     | style of filenames of arcmail bundles             |
| • [DefArcmailSize](DefArcmailSize#DefArcmailSize):                         |     | default size for arcmail bundle                   |
| • [DisableTID](DisableTID#DisableTID):                                     |     | disable adding TID to messages                    |
| • [DisablePID](DisablePID#DisablePID):                                     |     | disable adding PID to messages                    |
| • [DisableKludgeRescanned](DisableKludgeRescanned#DisableKludgeRescanned): |     | disable adding kludge @RESCANNED to messages      |
| • [IgnoreCapWord](IgnoreCapWord#IgnoreCapWord):                            |     | ignore Capability Word in pkt files               |
| • [IgnoreSeen](IgnoreSeen#IgnoreSeen):                                     |     | ignore SEEN-BYs and pack mail for link            |
| • [KeepTrsFiles](KeepTrsFiles#KeepTrsFiles):                               |     | keep transit files                                |
| • [KeepTrsMail](KeepTrsMail#KeepTrsMail):                                  |     | keep transit netmail messages                     |
| • [KludgeAreaNetmail](KludgeAreaNetmail#KludgeAreaNetmail):                |     | how to process netmail with kludge "AREA:NETMAIL" |
| • [LinkWithImportLog](LinkWithImportLog#LinkWithImportLog):                |     | list of areas only which should be linked         |
| • [NetmailFlag](NetmailFlag#NetmailFlag):                                  |     | create flag after unpacking netmail msg           |
| • [NoProcessBundles](NoProcessBundles#NoProcessBundles):                   |     | no unpack arcmail bundles                         |
| • [Origin](Origin#Origin):                                                 |     | add specified origin to hpt messages              |
| • [PackNetMailOnScan](PackNetMailOnScan#PackNetMailOnScan):                |     | pack netmail found in EchoTossLog file when scan  |
| • [ProcessPkt](ProcessPkt#ProcessPkt):                                     |     | execute string before tossing pkts                |
| • [RecodeMsgBase](RecodeMsgBase#RecodeMsgBase):                            |     | allow recoding of message base                    |
| • [Remap](Remap#Remap):                                                    |     | remap mail to other address                       |
| • [Route](Route#Route):                                                    |     | routing of netmails                               |
| • [RouteFile](RouteFile#RouteFile):                                        |     | routing of netmails with file attached            |
| • [RouteMail](RouteMail#RouteMail):                                        |     | routing of netmails without file attached         |
| • [SeparateBundles](SeparateBundles#SeparateBundles):                      |     | move echomail for each link to his own directory  |
| • [SetConsoleTitle](SetConsoleTitle#SetConsoleTitle):                      |     | schange conesole title under win32                |
| • [SortEchoList](SortEchoList#SortEchoList):                               |     | echolist sort mode                                |
| • [TearLine](TearLine#TearLine):                                           |     | add specified tearline to hpt messages            |
| • [TossingExt](TossingExt#TossingExt):                                     |     | extension of mail files while tossing             |

------------------------------------------------------------------------

Next: [Files and Paths](Files-and-Paths#Files-and-Paths), Previous: [Using config](Using-config#Using-config), Up: [Configuration Reference](Configuration-Reference#Configuration-Reference)   \[[Contents](index#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index#Keyword-Index "Index")\]
