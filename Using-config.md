<span id="Using-config"></span>

Next: [Keywords](Keywords.md#Keywords), Previous: [Configuration Reference](Configuration-Reference.md#Configuration-Reference), Up: [Configuration Reference](Configuration-Reference.md#Configuration-Reference)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="Using-config-1"></span>

### 3.1 Using config

Although HPT uses fidocongig, not all config statements refer to hpt. Hpt ignores all unused config statements.The Husky Fidonet Software project concept is to use one config file for all fidonet programs.

<span id="Predefined-config-variables"></span>

#### 3.1.1 Predefined config variables

In some cases need use different values for one statement in hpt, htick and/or other husky programs (called *modules*). It solve using config variable `module`: hpt define the `module` variable with value `hpt` and you may use if-elseif-else-endif conditions statements sequence like as:

``` example
if "[module]"=="hpt"
  Origin   High Portable Tosser at my node
elseif "[module]"=="htick"
  Origin   High Portable Ticker at my node
else
  Origin   My node
endif
```

HPT define config variable `version` with value set to hpt version like `MAJOR.MINOR.PATHLEVEL`, i.e. `1.9.0` or `1.4.1`. You may use this variable too for make common config for several hpt versions.

To test config for hpt only you may call tparser tool with parameters `-Dmodule=hpt` and (if need) `-Dversion=1.9.0` (tparser included into fidoconfig package) like this:

``` example
tparser -Dmodule=hpt
tparser -Dmodule=hpt -Dversion=1.9.0
```

<span id="Statements-order"></span>

#### 3.1.2 Statements order

Common rule for config statements order is: **Define object before using it!**.

Examples:

-   define addresses before any link, area and carbon definitions
-   define packers before any link definitions
-   define links before any area and route definitions
-   define links and areas before any carbon definitions

