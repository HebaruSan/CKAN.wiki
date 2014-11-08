# Getting Started

The CKAN is coded using C#/Mono 4.0. Free tools exist for all major platforms:

## Ubuntu

Essential: 

* `apt-get install mono-xbuild`

Nice to have:

* `apt-get install monodevelop`

If you'd like a more recent version of MonoDevelop than what's packaged with Ubuntu:

* `sudo apt-add-repository ermshiperete/monodevelop-beta`
* `sudo apt-get install monodevelop-5`

This will place monodevelop betas into `/opt/monodevelop`.

To create a command-line alias for the new monodevelop:

* `echo "alias monodevelop='/opt/monodevelop/bin/monodevelop-launcher.sh" >> ~/.bashrc`

(Alias will only be available in new shells).

## Mac

Help us, Mac users! How do you get started with mono development?

## Windows

Essential:

* IDE (pick one)
  * [Visual Studio Express](http://www.visualstudio.com/downloads/download-visual-studio-vs#d-express-windows-desktop)
  * [SharpDevelop](http://www.icsharpcode.net/OpenSource/SD/Download/)
  * [MonoDevelop / Xamarin Studio](http://monodevelop.com/Download)
* [NUnit](http://nunit.com/index.php?p=download)

Nice to have:

* Visual Studio Pro
  * [ReSharper](https://www.jetbrains.com/resharper/) (free license can be requested for open source projects)
