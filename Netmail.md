<span id="Netmail"></span>

Next: [ZoneGating](ZoneGating.md#ZoneGating), Previous: [Suffixes](Suffixes.md#Suffixes), Up: [Advanced Concepts](Advanced-Concepts.md#Advanced-Concepts)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="Defining-Several-Netmail-Areas-For-Several-Users"></span>

### 4.3 Defining Several Netmail Areas For Several Users

If you want receive netmail for one address in first netmail area, and for second address in second netmail area respectively, you must add `-a <ourAka>` to netmail area, like this:

Address 2:5000/117

Address 2:90/190

NetmailArea NetMail /home/ml/fido/msgb/netmail -b squish -a 2:5000/117

NetmailArea OtherNetMail /home/ml/fido/msgb/othernetmail -b squish -a 2:90/190
