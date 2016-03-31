This guide assume that you run the latest version of OS X and that your downloads go into the default "Downloads" directory.

* Download and install ~~[the latest build of Mono for Mac](http://www.mono-project.com/download/#download-mac)~~ [Mono 3] (http://download.mono-project.com/archive/3.12.1/macos-10-x86/MonoFramework-MDK-3.12.1.macos10.xamarin.x86.pkg)

_NOTE_: On OS X El Capitan you should download and install [Mono 4](http://download.mono-project.com/archive/4.2.1/macos-10-universal/MonoFramework-MDK-4.2.1.102.macos10.xamarin.universal.pkg)

* Get the latest version of CKAN from [the releases page](https://github.com/KSP-CKAN/CKAN/releases)

* Press Cmd+Spacebar on your keyboard, write "Terminal" and the press Enter

* In the terminal that opens write the following with an Enter keystroke after each line
```
cd Downloads

mono ckan.exe
```

Alternatively, install via Homebrew
```
brew tap homebrew/games
brew install ckan
ckan help
```

Note that installing via homebrew does not actually work (see [this issue](https://github.com/KSP-CKAN/CKAN/issues/1501)) as of 2016-Mar-31. Installing via the direct links above does work as expected.

Note that on some macs the loading of CKAN can generate spamming of Fontconfig warnings about not having a valid region tag and ignoring UTF-8 in the terminal. If this is the case the following line can be used instead of mono ckan.exe
```
LC_CTYPE="en_US.UTF-8" && mono ckan.exe
```
After ensuring that ckan.exe runs correctly you should check out the [CKAN OSX automator apps](https://github.com/KSP-CKAN/CKAN/issues/606).

After launching, go to the top of the CKAN window and click Settings>KSP Command line and change the path from what is there ![](http://imgur.com/tMZDRXC.png)

to ./KSP.app/Contents/MacOS/KSP ![](http://i.imgur.com/71toxpF.png)

_NOTE_: On OSX Yosemite, this needs to be `./KSP.app --args -single-instance`, per [this support issue](https://github.com/KSP-CKAN/CKAN/issues/1326#issuecomment-125541306).

You can verify that this is the correct path by going to your Kerbal Space Program folder, usually /Users/username/Library/Application Support/Steam/SteamApps/common/Kerbal Space Program ![](http://i.imgur.com/VU52ZUb.png)

Right clicking KSP and choosing "Show Package Contents" ![](http://i.imgur.com/1dPO5fs.png)

and finding the KSP executable ![](http://i.imgur.com/aJaPu50.png)