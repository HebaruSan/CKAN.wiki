# Frequently Asked Questions

This page is a wiki; please feel free to contribute, and **be bold** with your edits!

If your question isn't answered here, try our [IRC channel](https://www.esper.net/publicirc.php#ckan) which is often filled with helpful people! Just be patient in waiting for a response.

### I'm on Windows, and get an error when I click on any mod.

You could be using an older version of the .NET framework. The CKAN GUI requires [.NET 4.5](https://www.microsoft.com/en-au/download/details.aspx?id=30653) to run on Windows.

### How do I run the CKAN on Linux/Mac?

By using mono. Simply run `mono ckan.exe` on the command-line.

On Linux, if you have binutils setup to handle Mono programs you can run ckan.exe by typing it in the command prompt.

On most Linux desktops you can launch ckan by right clicking on it and selecting "run with Mono Runtime."  You can also create a program link ".desktop" file for it if you wish.

### Can I import/export my list of mods?

Yes! You should find a `CKAN/installed-default.ckan` file under your KSP directory. This contains everything you've currently got installed. If you're using a recent CKAN release, you can also use `File -> Export Installed Mods...` from the GUI, allowing you to export a file to a location of your choice.

To re-install all the mods, you can use `File -> Install from .ckan` in the GUI, or `ckan install -c installed-default.ckan` from the command-line.

### CKAN says my KSP directory isn't valid, I'm pretty sure it is. Help!

The CKAN checks for two things to determine if a KSP directory is "valid" or not:

- It must have a `GameData` directory inside it.
- It must have a `readme.txt` with a KSP-like `Version` line in it.

Usually when a directory is considered invalid, it's missing the `readme.txt` file, or that file has been overwritten. If you're using steam, asking your client to verify your installation can help. You can also get away with replacing the `readme.txt` with just the following if yours is missing:

```
Version 1.0.2
```

### Why does the CKAN insist on a readme file with the KSP version?

Believe it or not, this is the most reliable way to find your KSP version number, regardless of platform or build status.

### I've indexed my mod on the CKAN. Is there a graphic I can use to show this?

Yes! Try this one: [![](https://img.shields.io/badge/CKAN-Indexed-brightgreen.svg)](https://github.com/KSP-CKAN/CKAN/blob/master/GUI/assets/ckan-indexed-100.png)

If you want to add this notice to your forum thread, you can use the following line to add the graphic:
```
[URL="http://forum.kerbalspaceprogram.com/threads/100067"][IMG]https://img.shields.io/badge/CKAN-Indexed-brightgreen.svg[/IMG][/URL]
```

### I've just hit the 'submit to CKAN' button on KerbalStuff. Now what?

Thank you! We love getting new mods! Hitting the button sends us an automated [pull request](https://github.com/KSP-CKAN/NetKAN/pulls), although these only have the most bare-bones of details and still require a human to review and adjust, which can sometimes take a while. If you want to be that human, we have a [[detailed guide|Adding a mod to the CKAN]] for writing an indexing file that our bot can use (aka a .netkan file), although I'd also recommend hopping on our [IRC channel](https://www.esper.net/publicirc.php#ckan) if you need a hand, since that's where we coordinate most of our day-to-day efforts.

### Why do I need the CKAN? Can't I just go to the forums/Curse/KerbalStuff to download mods?

If you're a human, yes. However, the CKAN can also install, manage, and upgrade your mods automatically with just a few clicks. Installing a mod, or collection of mods, becomes as easy as ticking some boxes on the client and hitting "install".

Because CKAN knows which version of KSP you're running and the dependencies of the mods you are installing, it can help you in choosing only mods that are supported for your version, leading to safer, more stable installs.


### Will you support Curse for indexing mods?

We would *love* to be able to detect and index new releases from Curse, but Curse does not provide an API that we can access to do so.

If you're from Curse, then please [hop on our IRC channel](http://webchat.esper.net/?channels=ckan), or [open an issue](https://github.com/KSP-CKAN/CKAN/issues/new), and say hi!

### I want the newest version of mod X but CKAN only provide the previous one
CKAN employ bots to regularly check for updates of the indexed mods. Sometimes this doesn't work as well or fast as one might hope. Normally you will be able to see the update within hours of it hitting the repository the bots check for info (normally Github or SpaceDock). Some mods are maintained via other solutions and if that is the case it might be longer before CKAN indexes the new version. If you have seen a mod go without updates for a prolonged period of time even though a new version is available please [tell us](https://github.com/KSP-CKAN/CKAN/issues/new).

### How do mods become available via the CKAN?

They need to be indexed using a simple metadata file. These metadata files are hosted on the [CKAN-meta](https://github.com/KSP-CKAN/CKAN-meta) repository: anyone can contribute to it to make more mods available (when possible, it's courteous to inform a mod author that you're adding it).

For mods that are distributed through a site that gives us API access, this can be as simple as writing only a few lines. See [[adding a mod to the CKAN]] for more information.

### What is the NetKAN?

The NetKAN refers to our army of bots: they tirelessly watch out for new releases and keep the index up to date, so that you will be notified of eventual updates the next time you update your client's list.

These bots download the mod, extract any embedded metadata they find, and combine it with the release information to produce new entries in the CKAN index.

### What's the difference between a .ckan and a .netkan file?

Unless you're writing metadata, you don't have to care. If you *are* writing metadata, then the difference is:

- `.netkan` file - Something which contains a `$kref` field, and hence is not a *valid* CKAN document, but which can be transformed into one with the addition of external metadata.
- `.ckan` file - A fully rendered document describing a specific version of a mod, which no references to external metadata required.

The `netkan.exe` program can "inflate" a `.netkan` file into a `.ckan` one by looking up external metadata. The advantage of us having `.netkan` files is that we can inflate them automatically when new releases come out, meaning you need only write them once, and we'll index new versions forever.