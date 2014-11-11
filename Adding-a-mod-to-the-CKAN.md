# Introduction

**This guide needs work. Please add your own experiences and advice to it.**

Adding a mod to the CKAN is simply a matter of writing a small JSON file to describe the mod, its relationship with other mods, and the installation process. If you're releasing on KerbalStuff, or if your mod is packaged in the usual fashion, then the process is even easier!

If you need a hand, feel free to hop on IRC ([#ckan on irc.esper.net](http://webchat.esper.net/?channels=ckan)) or [open a new issue](https://github.com/KSP-CKAN/CKAN-meta/issues/new) on CKAN-meta and we'll be happy to help you!

You can also check out the [forum thread](http://forum.kerbalspaceprogram.com/threads/97434-The-Comprehensive-Kerbal-Archive-Network-Call-for-mod-participation) that contains more information and discussion.

## CKAN file guidelines

* Even if your mod bundles another mod, you should prefer to use a `depends` or `recommends` relationship, rather than using the bundled version. This allows for the other mod to be upgraded.
* Use `depends` *only* when your mod would be broken without the dependency installed. Use the `recommends` relationship for mods that should be installed as well, but are not absolutely required.
* Using `pre_depends` requires careful discussion and planning. Please [open an issue](https://github.com/KSP-CKAN/CKAN-meta/issues/new) if you need it.
* Your `recommends` list will be installed by default, but the user can choose not to.
* Use `suggests` for mods which give the user a richer experience, but are not required for typical play.
* Version strings without a leading `v` are preferred. (Eg: `1.2.3` is preferred over `v1.2.3`).

# Adding a mod to the CKAN

## 30 seconds guide (for KerbalStuff)

If your mod satisfies these three requirements:
1. it's hosted on KerbalStuff;
2. it's installed by copying over its folder to GameData;
3. it doesn't have any dependency;

then you can be compatible with CKAN with just one copy and paste!

    {
        "spec_version" : 1,
        "identifier"   : "YourModName",
        "$kref"        : "#/ckan/kerbalstuff"
    }

That's it: CKAN will search for a directory with the same name as `YourModName`, and will copy that to GameData.
You don't need to do anything else - CKAN can figure out all the other metadata from the KerbalStuff API, including author and latest version.

The best part is that, in this scenario, you'll never need to update this file again (unless your installation process changes): CKAN will keep the metadata up to date using the KerbalStuff release.

## Expanding on the default file

If your mod has more complicated installation instructions, or has third-party dependencies, you can easily add them manually.

### Adding dependencies

**NOTE**: you should not bundle your dependencies with your mod. While CKAN can still install it correctly in most cases, the bundled version will override the automatic dependency and thus it will prevent it from being upgraded.

If your mod depends on another mod, you can easily tell CKAN by adding just a few lines:

	{
    	...
        "depends": [
            { "name": "ModIdentifier" },
            { "name": "FakeMod" },
            { "name": "AwesomeTool"}
        ]
        ...
	}

and that's it! When a user tries to install your mod using CKAN, its dependencies will be also be automatically installed. CKAN won't install a mod unless it can resolve all the dependencies.

Remember to make sure to specify the CKAN's _identifier_ in the "name" field, or CKAN won't be able to resolve the dependency. You can look at the [CKAN-meta](https://github.com/KSP-CKAN/CKAN-meta) repository to find out what mods are supported and find their identifier.

### Adding installation instructions

If your mod has some more elaborate installation instructions, you can simply use an "install stanza" to make sure everything ends up in the right place:

	{
    	...
        "install": [
            { "file": "path/to/file",   "install_to": "GameData/MyMod/mySpecialFolder" }
            { "file": "path/to/folder", "install_to": "GameData/someSubFolder" }
          ],
        ...
	}

You just need to tell CKAN where every file or folder goes. The paths are resolved as follows:
* the input path is resolved relative to the packaged zip file: please note that "file" can also point to folders.
* the "install_to" path is relative to the location of KSP's executable. This allows you to install files and folders outside GameData: for example, this

		{
        	...
            "install": [
                { "file": "MyMod", "install_to": "GameData" },
                {
                  "file": "Ships",
                  "install_to": "Ships",
                  "optional": true,
                  "description": "My awesome ships"
                }
              ],
        	...
        }

	will install some craft files alongside the main mod.

### More examples

If you are still confused, you might be able to solve your problems by taking a look at the metadata files of other mods. You will find all of them at the [CKAN-meta](https://github.com/KSP-CKAN/CKAN-meta) repository.

Remember that we are very happy to help you if you need a hand!

# Validating CKAN files.

You should not include your newly created file in your package right away: you should first check that CKAN is able to parse the file and finds no issues with it.

The [CKAN repository](https://github.com/KSP-CKAN/CKAN) has a `bin/ckan-validate` program that can be used to check your work (given as a command line argument). It requires that you have both Perl and Java runtimes installed, but otherwise has no dependencies.

The CKAN-meta repository is already configured to use [travis-ci](https://travis-ci.org/) for continuous integration testing. You may wish to enable travis on your fork, to alert you of any problems before making a pull request.

You can test your CKAN file with the client by specifying your fork when doing an update. Assuming you're doing your work on the master branch, you can:

```
ckan update --repo=https://github.com/YOUR_USERNAME_GOES_HERE/CKAN-meta/archive/master.zip
ckan install YourNewModName
```

# Requesting support for a mod on the CKAN

While we *love* submissions of new CKAN files, it's also completely fine to [request a mod](https://github.com/KSP-CKAN/CKAN-meta/issues/new) be added. If you're the author of said mod, please make sure you mention that. If you know the author is on github, it's polite to tag them in the request when you open it.