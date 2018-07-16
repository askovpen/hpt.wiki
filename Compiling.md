<span id="Compiling"></span>

Next: [Support](Support.md#Support), Previous: [Download](Download.md#Download), Up: [Installation](Installation.md#Installation)   \[[Contents](index.md#SEC_Contents "Table of contents")\]\[[Index](Keyword-Index.md#Keyword-Index "Index")\]

------------------------------------------------------------------------

<span id="Compiling-the-Source-Code"></span>

### 2.2 Compiling the Source Code

1. The smapi and fidoconf packages are required for hpt.

2. Put the fidoconfig and smapi packages in the directory where the other packages of fido linux reside:

/usr/src/packages/

-&gt; smapi/

-&gt; hpt/

-&gt; fidoconfig/

3. Compile and install smapi and fidoconf packages. Use "Makefile" for dynamic executables and makefile.lnx (or what you need) for static ones.

4. Compile and install hpt:

$ make

$ make install

You should use the \_same\_ makefiles in smapi, fidoconf and hpt.
