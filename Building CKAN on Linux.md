Building CKAN from master is very simple, but may be non- obvious to new users. This guide will explain how to build the most recent version of CKAN from source.

*1) Clone the neccessary repositories*

```
git clone --depth=1 https://github.com/KSP-CKAN/CKAN-core.git CKAN-core
git clone --depth=1 https://github.com/KSP-CKAN/CKAN-GUI.git CKAN-gui
git clone --depth=1 https://github.com/KSP-CKAN/CKAN-cmdline.git CKAN-cmdline
```

*2) Build the code*

```
xbuild CKAN-core/CKAN-core.sln
xbuild CKAN-cmdline/CKAN-cmdline.sln
```

*3) (Optional) Run the test suite (Requires a running X server)*

```
nunit-console --exclude=FlakyNetwork CKAN-core/Tests/bin/Debug/Tests.dll
nunit-console --exclude=FlakyNetwork CKAN-GUI/Tests/bin/Debug/Tests.dll
```

*4) Repack the build artifacts into ckan.exe*

```
chmod a+x CKAN-core/packages/ILRepack.1.25.0/tools/ILRepack.exe
CKAN-core/packages/ILRepack.1.25.0/tools/ILRepack.exe /target:exe /out:ckan.exe CKAN-cmdline/bin/Debug/CmdLine.exe CKAN-cmdline/bin/Debug/CKAN-GUI.exe CKAN-cmdline/bin/Debug/ChinhDo.Transactions.dll CKAN-cmdline/bin/Debug/CKAN.dll CKAN-cmdline/bin/Debug/CommandLine.dll CKAN-cmdline/bin/Debug/ICSharpCode.SharpZipLib.dll CKAN-cmdline/bin/Debug/log4net.dll CKAN-cmdline/bin/Debug/Newtonsoft.Json.dll
```

If nothing failed, the new `ckan.exe` will reside in the current working directory.