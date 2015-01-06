As of version [..](https://github.com/KSP-CKAN/CKAN/releases), the CKAN-GUI supports external plugins which can modify and extend the interface and the behavior of the client. This guide is intended for .NET developers who wish to create their own plugins for ckan.exe.

This guide uses code from the [WebBrowser plugin sample](https://github.com/AlexanderDzhoganov/CKAN-GUI-plugin-samples/tree/master/WebBrowserPlugin), if you are ever in doubt look there first.

**Setting up your development environment**

Windows users should use the latest available Visual Studio version (free edition is fine), Linux/ OSX users should use [MonoDevelop](http://www.monodevelop.com/).
Compiling CKAN plugins requires the same setup as CKAN itself, so please follow [this cross- platform CKAN build guide](https://github.com/KSP-CKAN/CKAN-support/wiki/Build-Environment) to finish setting everyting up.

