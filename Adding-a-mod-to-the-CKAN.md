This page is a wiki; please feel free to contribute, and **be bold** with your edits!

# Adding a mod to the CKAN

Adding a mod to the CKAN is simply a matter of writing a small [JSON](http://en.wikipedia.org/wiki/JSON) file to describe the mod, its relationship with other mods, and the installation process. If you're releasing on KerbalStuff, or if your mod is packaged in the usual fashion, then the process is even easier!

**NOTE: You don't need to include the metadata file in your mod:** in fact, we advise you *not* to include it in your package: you should instead submit it to the [NetKAN](https://github.com/KSP-CKAN/NetKAN) repository. We are happy to receive pull requests!

If you need a hand to write or submit your file, feel free to hop on IRC ([#ckan on irc.esper.net](http://webchat.esper.net/?channels=ckan)) or [open a new issue](https://github.com/KSP-CKAN/CKAN-meta/issues/new) on CKAN-meta and we'll be happy to help you!

You can also check out the [forum thread](http://forum.kerbalspaceprogram.com/threads/100067) that contains more information and discussion.

## Before you start

It's recommended that you go to the [CKAN release page](https://github.com/KSP-CKAN/CKAN/releases) and download the latest `ckan.exe` and to [CKAN-nightly](https://github.com/KSP-CKAN/CKAN-nightly/releases] to get the latest `netkan.exe`. These utilities require *only* a Mono/.NET 4.0 environment to run, and hence are compatible with Windows, Linux, and Mac!

You will need both of them if you want to verify your file.

## 30 seconds guide (for KerbalStuff)

If your mod satisfies these three requirements:

1. it's hosted on KerbalStuff;
2. it's installed by copying over its folder to GameData;
3. it doesn't have any dependencies;

then we just need two small pieces of information and you are good to go! Save the following into a file called `YourModName.netkan`:

    {
        "spec_version" : 1,
        "identifier"   : "YourModName",
        "$kref"        : "#/ckan/kerbalstuff/<ksid>",
        "x_netkan_license_ok": true
    }

and fill in the name of your mod and the number of your mod in the KerbalStuff index. Be aware that the identifier should contain only alphanumeric characters, and will identify your mod uniquely.

 **TOPTIP:** You can use the `netkan` tool to verify your file: `netkan -v YourModName.netkan`

That's it: now you only need to let us have this file. The preferred method of contribution is to open a pull request to the NetKAN repository, but feel free to open a new issue if you need help with this!

The `<ksid>` should be replaced with the KerbalStuff ID of your mod. This is an integer number and you can find it in the URL of your mod's page:

	kerbalstuff.com/mod/<ksid>/YourModName

You don't need to do anything else, *ever* - CKAN can figure out all the other metadata from the KerbalStuff API, including author and latest version.

Once this file is added to the index, CKAN will search for a directory with the same name as `YourModName`, and will copy that to GameData. **Your identifier *must* be the same name as the directory you wish to copy to GameData**: if this is not the case, we are also going to need some installation instructions to know what ckan should install.

If your mod has a more complex installation process or needs some dependencies to work, check out the [rest of the guide](#expanding-on-the-default-file).

## 2 minute guide (for Github)

If your mod is released through Github, you need to provide us a little more info. Save the following into a file called `YourModName.netkan`:

    {
        "spec_version" : 1,
        "identifier"   : "YourModName",
        "$kref"        : "#/ckan/github/<user>/<repo>",
        "name"         : "User-friendly name for your mod",
        "abstract"     : "A short description of what your mod does",
        "license"      : "CC-BY-4.0",
        "ksp_version"  : "0.25"
    }

In this case, `<user>` is your GitHub username, and `<repo>` is your repository (Eg: `#/ckan/pjf/DogeCoinFlag`).

Remember, you will have to update the `ksp_version` manually, since Github can't provide us with this information.

## Github and KerbalStuff

If your file is released on both Github and KerbalStuff, it is preferred that you use the KerbalStuff reference over the Github reference. The netkan automated parser has an easier time processing information out of the KerbalStuff API.

## 5 Minutes guide (for other hosting solutions)

If your mod uses an hosting solution other than KerbalStuff or Github, it might still be possible to include it in the CKAN as long as the hosting allows automated downloads and you are willing to fill in a little bit of information.  Save the following into a file called `YourModName.ckan`:

    {
    	"spec_version": 1,
      	"identifier"  : "YourModIdentifier",
      	"name"        : "User-friendly name for your mod",
        "author"	  : [ "author1", "author2", "author3" ],
      	"version"	  : "1.2.3",
      	"abstract"	  : "A short description of what your mod does",
		"ksp_version" : "0.25",
      	"license"	  : "GPL-3.0",
        
      	"download": "http://www.direct-link.to/your-zip-file.zip"
    }

Please make sure that automated downloads are possible *and* allowed by your hosting solution.

 **TOPTIP:** You can use the `ckan` GUI to test installing your mod: `File -> Install from .ckan`

These files should be submitted directly to the CKAN-meta repository: our bots will not be able to pick up new releases automatically for these mods.

## Licensing

The ckan bots need to run some checks on your file before they can accept it as valid. Unfortunately, this comes with an unpleasant restriction: your file will only be accepted if the license matches one defined in the [CKAN schema](https://github.com/pjf/CKAN/blob/master/CKAN.schema).

Please choose a license from that list to ensure that the bots can recognize it.

## KSP-AVC support

If your distribution contains a valid `.version` file for [KSP-AVC](http://forum.kerbalspaceprogram.com/threads/79745), we can search it for information about which versions of KSP your mod works with. This is done with just one special line:

    "$vref" : "#/ckan/ksp-avc"

This is particularly useful for Github (which doesn't natively provide KSP version information) and for KerbalStuff (which doesn't allow for a range of KSP versions to be supported). You should leave out the `ksp_version` field if you do this.

## Testing your file

In all the examples above, we've written a "NetKAN" file, which queries an external website for information on new releases. This is the preferred way to add a mod to the CKAN, as it means new releases can be detected automatically. In many cases, you never need change these files again; our bots will do all the hard work for you.

You can test to see if this works, and see the resulting metadata, by using the `netkan.exe` utility. This is a command-line only program, and you can run it simply by providing your module's name:

    netkan.exe --verbose YourModName.netkan

This will produce a `.ckan` file in the same directory. You can leave the `--verbose` switch out, but then the tool will be silent unless something goes wrong.

Having inflated the metadata using the `netkan` tool, you can try installing your mod:

    ckan.exe install -c YourModName-v1.2.ckan

And you can then view the files installed:

    ckan.exe show YourModName

If that worked, great! Your mod is now officially compatible with the CKAN: you should [open an issue on the NetKAN](https://github.com/KSP-CKAN/NetKAN/issues/new) so that we can include your file in our index.

## Expanding on the default file

If your mod has more complicated installation instructions, or has third-party dependencies, you can add them manually and the CKAN client will make sure your instructions are followed during installation.

### Adding dependencies

If you have no dependencies, you can skip this section entirely.

**NOTE**: While you may bundle your dependencies with your mod for regular users, you should _always_ use an explicit `depends` relationship rather than getting the CKAN client to install bundled files. Doing so will not only prevent users from upgrading your dependencies, but will also prevent other mods from using them.

If your mod depends on another mod, you can easily tell CKAN by adding just a few lines:

    {
        "spec_version" : 1,
        "identifier"   : "YourModName",
        "$kref"        : "#/ckan/kerbalstuff/<ksid>",

        "depends": [
            { "name": "ModIdentifier" },
            { "name": "FakeMod" },
            { "name": "AwesomeTool"}
        ]
        
    }

and that's it! When a user tries to install your mod using CKAN, its dependencies will be also be automatically installed. The CKAN won't install a mod unless it can resolve all the dependencies.

Remember to make sure to specify the CKAN's _identifier_ in the "name" field, or CKAN won't be able to resolve the dependency. You can look at the [CKAN-meta](https://github.com/KSP-CKAN/CKAN-meta) repository to find out what mods are supported and find their identifier.

**Don't use `depends` unless you really have to**: use them only for things that are _absolutely necessary_ for your mod to function. This means your mod can be installed even if one of the other mods isn't available (which often happens soon after a new KSP release), and gives the user more control over their install.

### Adding recommendations

You can do exactly the same with `recommends` and `suggests`:
- `recommends` says that modules *should* be installed with your mod, but they're not absolutely required. These are installed by default unless the user deselects them: use them _sparingly!_
- `suggests` indicates these modules are great things to install as well, but won't be installed by default. This should be your preferred method to suggest another mod to the user.

### Adding installation instructions

If your mod has some more elaborate installation instructions, you can simply use an "install stanza" to make sure everything ends up in the right place. The simplest case is when your mod name is different from the directory you need to install; for example, if you group all your mods into a single directory with your author name:

    {
        "spec_version" : 1,
        "identifier"   : "YourModName",
        "$kref"        : "#/ckan/kerbalstuff/<ksid>",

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

**Please *don't* use this to install any mods you've bundled in your archive (like ModuleManager). This *will* cause conflicts. Please use an explicit depends instead.**

The paths are resolved as follows:

* The input path is resolved relative to the packaged zip file: please note that "file" can (and usually does) point to folders.
* The "install_to" path is one of these four special folders:
	* `GameData`
	* `Ships`
	* `Tutorials`
	* `GameRoot`

### More examples

If you are still confused, you might be able to solve your problems by taking a look at the metadata files of other mods. The [NetKAN](https://github.com/KSP-CKAN/NetKAN/tree/master/NetKAN) has many examples which our indexer uses. If you feel comfortable using git, you can also send us pull requests to this location!

### The full spec

If you need it, the complete CKAN metadata spec is available, in both [human readable](https://github.com/KSP-CKAN/CKAN/blob/master/Spec.md) and [machine readable](https://github.com/KSP-CKAN/CKAN/blob/master/CKAN.schema) format. The CKAN provides both a lot of power and flexibility, so check out the spec for more things you can do!

# Adding your mod to the NetKAN

If you've got everything working, then [open an issue on the NetKAN](https://github.com/KSP-CKAN/NetKAN/issues/new) and include a copy of your file! If you're familiar with git and github, then we love pull-requests even more!

## Requesting support for a mod on the CKAN

While we *love* submissions of new CKAN files, it's also completely fine to [request a mod](https://github.com/KSP-CKAN/NetKAN/issues/new) be added. If you're the author of said mod, please make sure you mention that. If you know the author is on github, it's polite to tag them in the request when you open it.

## CKAN file guidelines

* Even if your mod bundles another mod, you should prefer to use a `depends` or `recommends` relationship, rather than using the bundled version. This allows for the other mod to be upgraded, and prevents conflicts.
* Use `depends` *only* when your mod would be broken without the dependency installed. Use the `recommends` relationship for mods that should be installed as well, but are not absolutely required.
* Your `recommends` list will be installed by default, but the user can choose not to.
* Use `suggests` for mods which give the user a richer experience, but are not required for typical play.

# Help! I need to overwrite another mod's files

By design, the CKAN does not allow the overwriting of files, nor does it allow installation order to be specified. This not only gives us a number of strong mathematical assurances (we can analyze dependencies as a set, rather than a graph), but it also means we can immediately detect conflicts, and we don't have to worry about mods installed "earlier" in the install overwriting those from "later" in the install when they're upgraded.

The ideal solution (when you can't use ModuleManager) to this is to split configuration from content. TACLS is a great example here; TACLS give you the core, but depends upon the virtual "TACLS-Config" package. That can be provided by TACLS-Config-Stock, or TACLS-Config-RealismOverhaul, which both conflict and provide TACLS-Config, which means that you can only have one installed at a time. If you're running RealismOverhaul, then it depends upon TACLS-Config-RealismOverhaul, so you get the right one. And if you're not running RO, then you'll get the stock config, because the RO config depends upon RO.

Note that this makes it absolutely clear which package owns which files. If you were to upgrade TACLS, you'd still keep the RealismOverhaul configs for it if they were installed.

Of course, the module authors needn't split their configuration from their content at all; instead our metadata documents specify the TACLS config file that comes with TACLS for "Stock", and the one that comes with RealismOverhaul for RO. No extra files are downloaded, but the end result is we still have strong assurances as to file ownership and consistency.