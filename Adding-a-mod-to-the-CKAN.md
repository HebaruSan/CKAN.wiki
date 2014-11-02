# Introduction

**This guide needs work. Please add your own experiences and advice to it.**

Adding a mod to the CKAN is simply a matter of writing a machine readable (JSON) file to describe the mod, its relationship with other mods, and the files it contains. If you're releasing on KerbalStuff, or if your mod is packaged in a standard fashion, then the process is even easier!

If you need a hand, feel free to hop on IRC ([#ckan on irc.esper.net](http://webchat.esper.net/?channels=ckan)) and we'll be happy to help!

## Quickstart (KerbalStuff)

If you're already making releases through KerbalStuff or Github, then getting
added to the CKAN is much easier, as both these services provide us with much
of the metadata we need. For a mod which is bundled in the standard fashion,
our metadata file can be as simple as:

    {
        "spec_version" : 1,
        "identifier"   : "YourModName",
        "$kref"        : "#/ckan/kerbalstuff"
    }

Provided that your mod contains a directory with the same name as
`YourModName`, it will be located and installed.

The top post on our [forum thread](http://forum.kerbalspaceprogram.com/threads/97434-The-Comprehensive-Kerbal-Archive-Network-Call-for-mod-participation) has more discussion, but we'd love that information to be moved here.

# Requesting support for a mod on the CKAN

While we *love* submissions of new CKAN files, it's also completely fine to [request a mod](https://github.com/KSP-CKAN/CKAN-meta/issues/new) be added. If you're the author of said mod, please make sure you mention that. If you know the author is on github, it's polite to tag them in the request when you open it.

# Adding a mod to the CKAN

## Validating CKAN files.

The [CKAN repository](https://github.com/KSP-CKAN/CKAN) has a `bin/ckan-validate` program that can be used to check your work (given as a command line argument). It requires that you have both Perl and Java runtimes installed, but otherwise has no dependencies.

The CKAN-meta repository is already configured to use [travis-ci](https://travis-ci.org/) for continuous integration testing. You may wish to enable travis on your fork, to alert you of any problems before making a pull request.

You can test your CKAN file with the client by specifying your fork when doing an update. Assuming you're doing your work on the master branch, you can:

```
ckan update --repo=https://github.com/YOUR_USERNAME_GOES_HERE/CKAN-meta/archive/master.zip
ckan install YourNewModName
```


## CKAN file guidelines

* Even if your mod bundles another mod, you should prefer to use a `depends` or `recommends` relationship, rather than using the bundled version. This allows for the other mod to be upgraded.
* Use `depends` *only* when your mod would be broken without the dependency installed. Use the `recommends` relationship for mods that should be installed as well, but are not absolutely required.
* Using `pre_depends` requires careful discussion and planning. Please [open an issue](https://github.com/KSP-CKAN/CKAN-meta/issues/new) if you need it.
* Your `recommends` list will be installed by default, but the user can choose not to.
* Use `suggests` for mods which give the user a richer experience, but are not required for typical play.
* Version strings without a leading `v` are preferred. (Eg: `1.2.3` is preferred over `v1.2.3`).
