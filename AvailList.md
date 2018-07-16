<span id="AvailList"></span>

Next: [DailyBundles](DailyBundles.md#DailyBundles), Previous: [AutoPause](AutoPause.md#AutoPause), Up: [Link Keywords](Link-Keywords.md#Link-Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="AvailList-1"></span>

#### 3.4.10 AvailList

<span id="index-AvailList"></span>

Syntax:  
`AvailList (Full|Unique|UniqueOne)`

Example:  
`AvailList Full`

This statement specify variant for reply to %avail command for current link:

|              |                                                                                  |
|--------------|----------------------------------------------------------------------------------|
| \* Full      | produce full areas list for each uplink with avaiable forward subscribe for link |
| \* Unique    | like `Full` but exclude dulicated areas for each next uplink                     |
| \* UniqueOne | produce one list: all areas from all uplinks without duplicates                  |

Default value is `AvailList Full`.

This statement can only be repeated for different links.
