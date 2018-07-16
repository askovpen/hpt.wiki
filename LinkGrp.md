<span id="LinkGrp"></span>

Next: [LinkMsgBaseDir](LinkMsgBaseDir.md#LinkMsgBaseDir), Previous: [LinkBundleNameStyle](LinkBundleNameStyle.md#LinkBundleNameStyle), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="LinkGrp-1"></span>

#### 3.4.19 LinkGrp

<span id="index-LinkGrp"></span>

Syntax:  
`LinkGrp <Group name>`

Example:  
`LinkGrp INTERNATIONAL`

Specifies a group to use for areas auto-created from this link. Also link can delete echo areas in his `LinkGrp` group.

In this exmaple:

1) string `INTERNATIONAL` will be added to a new area record unless `AutoCreateDefaults` defines implicit group;

2) links that have no access to group `INTERNATIONAL` can’t forward requests to uplink with `LinkGrp INTERNATIONAL`;

3) this link can delete echo areas with `-g INTERNATIONAL` group if `AdvancedAreafix` is enabled for this link.

See [AdvancedAreafix](AdvancedAreafix.md#AdvancedAreafix).

This statement can only be repeated for different links.
