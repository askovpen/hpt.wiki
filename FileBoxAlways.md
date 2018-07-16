<span id="FileBoxAlways"></span>

Next: [LinkBundleNameStyle](LinkBundleNameStyle.md#LinkBundleNameStyle), Previous: [FileBox](FileBox.md#FileBox), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="FileBoxAlways-1"></span>

#### 3.4.17 FileBoxAlways

<span id="index-FileBoxAlways"></span>

Syntax:  
`FileBoxAlways <bool>`

Example:  
`FileBoxAlways`

Pack to link `FileBox` even if link is not busy. By default outbound is used when link is not busy.

This statement can only be repeated for different links. Works only for links which have `FileBox` or when `FileBoxesDir` is set.

See [FileBox](FileBox.md#FileBox), See [FileBoxesDir](FileBoxesDir.md#FileBoxesDir).
