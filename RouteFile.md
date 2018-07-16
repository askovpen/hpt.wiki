<span id="RouteFile"></span>

Next: [RouteMail](RouteMail.md#RouteMail), Previous: [Route](Route.md#Route), Up: [Keywords](Keywords.md#Keywords)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="RouteFile-1"></span>

#### 3.2.26 RouteFile

<span id="index-RouteFile"></span>

Syntax:  
`routeFile <flavour> <target> <linkWW> [<linkWW> ...]`

Example:  
`routeFile crash 2:2433/1245 2:2433/* 2:2432/*`

This statement is the same as the `Route` statement, but applies only to msgs with file attaches. Files are routed with netmail msgs. If no `RouteFile` defined, then files will be not routed at all!

This statement can be repeated.
