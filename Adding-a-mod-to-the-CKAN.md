# Introduction

Adding a mod to the CKAN is simply a matter of writing a machine readable (JSON) file to describe the mod, its relationship with other mods, and the files it contains. There are many examples to look at in the [CKAN-meta](https://github.com/KSP-CKAN/CKAN-meta) repository, which is also considered the authoritative source of information by the CKAN client.

If you need a hand, feel free to hop on IRC ([#ckan on irc.esper.net](http://webchat.esper.net/?channels=ckan)) and we'll be happy to help!

# Requesting support for a mod on the CKAN

While we *love* submissions of new CKAN files, it's also completely fine to [request a mod](https://github.com/KSP-CKAN/CKAN-meta/issues/new) be added. If you're the author of said mod, please make sure you mention that. If you know the author is on github, it's polite to tag them in the request when you open it.

# Adding a mod to the CKAN

## Quickstart

Submitting a CKAN file requires a free github account. This guide assumes a basic familiarity with git.

1. [Fork the CKAN-meta](https://github.com/KSP-CKAN/CKAN-meta/fork) repository and clone.
1. The name of your mod is *always* the name that ModuleManager would detect it by. If it contains a DLL, use that name.
1. Name your file in the form `Identifier-Version.ckan`. For example: `SpaceBees-1.3.3.7.ckan`.
1. Write a CKAN file, making sure you follow [the spec](https://github.com/KSP-CKAN/CKAN/blob/master/Spec.md).
1. Submit a pull request. A bot (travis-ci) will automatically check your work, and a human will review it.
1. You're done!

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
