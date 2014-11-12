# Introduction

**This guide is a wiki YOU can edit! Please add your own advice and experiences to it.**

Adding a mod to the CKAN is simply a matter of writing a small JSON file to describe the mod, its relationship with other mods, and the installation process. If you're releasing on KerbalStuff, or if your mod is packaged in the usual fashion, then the process is even easier!

If you need a hand, feel free to hop on IRC ([#ckan on irc.esper.net](http://webchat.esper.net/?channels=ckan)) or [open a new issue](https://github.com/KSP-CKAN/CKAN-meta/issues/new) on CKAN-meta and we'll be happy to help you!

You can also check out the [forum thread](http://forum.kerbalspaceprogram.com/threads/97434-The-Comprehensive-Kerbal-Archive-Network-Call-for-mod-participation) that contains more information and discussion.

# Adding a mod to the CKAN

## Before you start

It's recommended that you go to the [CKAN release page](https://github.com/KSP-CKAN/CKAN/releases) and download the latest `ckan.exe` and `netkan.exe` utilities. These require *only* a Mono/.NET 4.0 environment to run, and hence are compatible with Windows, Linux, and Mac!

## 30 seconds guide (for KerbalStuff)

If your mod satisfies these three requirements:

1. It's hosted on KerbalStuff;
2. It's installed by copying over its folder to GameData;
3. It doesn't have any dependencies;

then you can be compatible with CKAN with just one copy and paste! Save the following into a file called `YourModName.netkan`:

    {
        "spec_version" : 1,
        "identifier"   : "YourModName",
        "$kref"        : "#/ckan/kerbalstuff/:ksid"
    }

That's it: CKAN will search for a directory with the same name as `YourModName`, and will copy that to GameData. **Your identifier *must* be the same name as the directory you wish to copy to GameData.**

The `:ksid` should be replaced with the KerbalStuff ID of your mod. This is an integer number and you can find it in the URL of your mod's page:

	kerbalstuff.com/mod/<ksid>/YourModName

You don't need to do anything else - CKAN can figure out all the other metadata from the KerbalStuff API, including author and latest version.

## 2 minute guide (for Github)

If your file is released on Github, you need to provide us a little more info:

    {
        "spec_version" : 1,
        "identifier"   : "ExtraTrees",
        "$kref"        : "#/ckan/github/:user/:repo",
        "name"         : "Extra Trees",
        "abstract"     : "Provides extra trees around the KSP space centre",
        "license"      : "CC-BY-4.0",
        "ksp_version"  : "0.25"
    }

In this case, `:user` is your GitHub username, and `:repo` is your repository (Eg: `#/ckan/pjf/DogeCoinFlag`).

Remember, you will have to update the `ksp_version` manually, since Github can't provide us with this information.

## ksp-avc support

If your distribution contains a valid `.version` file, we can search it for information about which versions of KSP your mod works with, this is done with another special line:

    "$vref" : "#/ckan/ksp-avc"

This is particularly useful for Github, which doesn't natively provide KSP version information, and for KerbalStuff, which doesn't allow for a range of KSP versions to be supported. You can (and should) leave out the `ksp_version` field if you do this.

## Testing your file

In all the examples above, we've written a "NetKAN" file, which queries an external website for information on new releases. This is the preferred way to add a mod to the CKAN, as it means new releases can be detected automatically. In many cases, you never need change these files again; our bots will do all the hard work.

You can test to see if this works, and see the resulting metadata, by using the `netkan.exe` utility. This is a command-line only program, and you can run it simply by providing your module's name:

    netkan.exe --verbose YourModName.netkan

This will produce a `.ckan` file in the same directory. You can leave the `--verbose` switch out, but then the tool will be silent unless something goes wrong.

Having inflated the metadata using the `netkan` tool, you can try installing your mod:

    ckan.exe install -c YourModName-v1.2.ckan

## Expanding on the default file

If your mod has more complicated installation instructions, or has third-party dependencies, you can add them manually.

### Adding dependencies

If you have no dependencies, you can skip this section entirely.

**NOTE**: While you may bundle your dependencies with your mod for regular users, you should always use an explicit `depends` relationship rather than getting the CKAN client to install bundled files. Doing so will not only prevent users from upgrading your dependencies, but will also prevent other mods from using them.

If your mod depends on another mod, you can easily tell CKAN by adding just a few lines:

    {
        "spec_version" : 1,
        "identifier"   : "YourModName",
        "$kref"        : "#/ckan/kerbalstuff/:ksid",

        "depends": [
            { "name": "ModIdentifier" },
            { "name": "FakeMod" },
            { "name": "AwesomeTool"}
        ]
        
    }

and that's it! When a user tries to install your mod using CKAN, its dependencies will be also be automatically installed. The CKAN won't install a mod unless it can resolve all the dependencies.

Remember to make sure to specify the CKAN's _identifier_ in the "name" field, or CKAN won't be able to resolve the dependency. You can look at the [CKAN-meta](https://github.com/KSP-CKAN/CKAN-meta) repository to find out what mods are supported and find their identifier.

You can exactly the same with `recommends` and `suggests`. `Recommends` says that modules *should* be installed with your mod, but they're not absolutely required. `Suggests` indicates these modules are great things to install as well, but won't be installed by default.

Where possible, you should use `recommends` or `suggests` rather than `depends`. This means your mod can be installed even if one of the other mods isn't available (which often happens soon after a new KSP release), and gives the user more control over their install.

### Adding installation instructions

If your mod has some more elaborate installation instructions, you can simply use an "install stanza" to make sure everything ends up in the right place. The simpliest case is when your mod name is different from the directory you need to install; for example, if you group all your mods into a single directory with your author name:

    {
        "spec_version" : 1,
        "identifier"   : "YourModName",
        "$kref"        : "#/ckan/kerbalstuff/:ksid",

        "install": [
            {
                "file"       : "GameData/MyAuthorName/ModName",
                "install_to" : "GameData"
            }
        ]
    }

You can have multiple install sections, if you need to install multiple parts:

        "install": [
            {
                "file"       : "GameData/MyAuthorName/ModName",
                "install_to" : "GameData"
            },
            {
                "file"       : "GameData/TextureReplacer",
                "install_to" : "GameData",
                "comment"    : "TextureReplacer configs for MyMod"
            }
        ]

Please *don't* use this to install any mods you've bundled in your archive (like ModuleManager). This *will* cause conflicts. Instead please use an explicit depends instead.

The paths are resolved as follows:

* The input path is resolved relative to the packaged zip file: please note that "file" can (and usually does) point to folders.
* The "install_to" path is one of four special strings: `GameData`, `Ships`, `Tutorials`, or `GameRoot`. For typical mods, you want `GameData`.

### More examples

If you are still confused, you might be able to solve your problems by taking a look at the metadata files of other mods. The [NetKAN](https://github.com/KSP-CKAN/NetKAN/tree/master/NetKAN) has many examples which our indexer uses. If you feel comfortable using git, you can also send us pull requests to this location!

### The full spec

If you need it, the complete CKAN metadata spec is available, in both [human readable](https://github.com/KSP-CKAN/CKAN/blob/master/Spec.md) and [machine readable](https://github.com/KSP-CKAN/CKAN/blob/master/CKAN.schema) format. The CKAN provides both a lot of power and flexibility, so check out the spec for more things you can do!

## Adding your mod to the NetKAN

If you've got everything working, then [open an issue on the NetKAN](https://github.com/KSP-CKAN/NetKAN/issues/new) and include a copy of your file! If you're familiar with git and github, then we love pull-requests even more!

# Requesting support for a mod on the CKAN

While we *love* submissions of new CKAN files, it's also completely fine to [request a mod](https://github.com/KSP-CKAN/NetKAN/issues/new) be added. If you're the author of said mod, please make sure you mention that. If you know the author is on github, it's polite to tag them in the request when you open it.

## CKAN file guidelines

* Even if your mod bundles another mod, you should prefer to use a `depends` or `recommends` relationship, rather than using the bundled version. This allows for the other mod to be upgraded, and prevents conflicts.
* Use `depends` *only* when your mod would be broken without the dependency installed. Use the `recommends` relationship for mods that should be installed as well, but are not absolutely required.
* Your `recommends` list will be installed by default, but the user can choose not to.
* Use `suggests` for mods which give the user a richer experience, but are not required for typical play.

