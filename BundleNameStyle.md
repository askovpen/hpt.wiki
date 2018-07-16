<span id="BundleNameStyle"></span>

Next: [DefArcmailSize](DefArcmailSize.md#DefArcmailSize), Previous: [BeforePack](BeforePack.md#BeforePack), Up: [Keywords](Keywords.md#Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="BundleNameStyle-1"></span>

#### 3.2.7 BundleNameStyle

<span id="index-BundleNameStyle"></span>

Syntax:  
`bundleNameStyle <timeStamp | addrDiff | addrsCRC32 | addrDiffAlways | addrsCRC32Always | Amiga>`

Example:  
`bundleNameStyle timeStamp`

This statement sets a rule for creating names of arcmail bundles:

`timeStamp`  
some kind of random names (current time + some counter).

`addrDiff`  
create name from difference of source and destination addreses. Always the same filename for every pair of links. Automatically switches to `timeStamp` when all alowed extensions have been used.

`addrsCRC32`  
create name from CRC32 of string composed from "hpt", source and destination addreses. Always the same filename for every pair of links, very unique. Automatically switches to `timeStamp` when all alowed extensions have been used.

`addrDiffAlways`  
the same as addrDiff but tries to use lower free numbers of extension in case when all higher numbers are already busy.

`addrsCRC32Always`  
the same as addrsCRC32 but tryes to use lower free numbers of extension in case when all higher numbers are already busy.

`Amiga)`  
Amiga Style Outbound (ASO). Bundles are created in [outbound](../fidoconfig/outbound.md#outbound) in FidoConfig Manual directory like this:

``` example
2.5000.117.1.hut
2.5000.117.1.mo0
```

If [SeparateBundles](SeparateBundles.md#SeparateBundles) is `on` and [packer](../fidoconfig/packer.md#packer) in FidoConfig Manual not defined, pkt is moved to `2.5000.117.1.sep` directory.

Extensions & prefixes in flo files are created as in `addrDiffAlways` algorithm.

Default value is `timeStamp`

This statement cannot be repeated.

See also [LinkBundleNameStyle](LinkBundleNameStyle.md#LinkBundleNameStyle).
