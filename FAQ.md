# Frequently Asked Questions

This page is a wiki; please **be bold** and add new sections or
correct existing ones as you see fit. Don't be afraid about screwing
up, it's *easy* to revert mistakes.

## Can't I just go to the forums/Curse/KerbalStuff to download mods?

If you're a human, yes. However, the CKAN can also install, manage, and upgrade your mods automatically with just a few clicks. Installing a mod, or collection of mods, becomes as easy as ticking some boxes on the client and hitting "install".

CKAN can also notify you when an update is available for your mods and install it automatically: if you have ever managed manually your collection of mods, you'll know how valuable this feature is!

Beause CKAN knows which version of KSP you're running and the dependencies of the mods you are installing, it can help you in choosing only mods that are supported for your version, leading to safer, more stable installs.

## Will you support Curse?

We would *love* to be able to detect and index new releases from Curse, but Curse does not provide an API that we can access to do so.

If you're from Curse, then please [hop on our IRC channel](http://webchat.esper.net/?channels=ckan), or [open an issue](https://github.com/KSP-CKAN/CKAN/issues/new), and say hi!

## How do mods become available via the CKAN?

They need to be indexed using a simple metadata file. These metadata files are hosted on the [CKAN-meta](https://github.com/KSP-CKAN/CKAN-meta) repository: anyone can contribute to it to make more mods available (but please only do so with the consent of the mod's authors).

For mods that are distributed through a site that gives us API access, this can be as simple as writing only a few lines. See [[adding a mod to the CKAN]] for more information.

## What is the NetKAN?

The NetKAN refers to our army of bots: they tirelessly watch out for new releases and keep the index up to date, so that you will be notified of eventual updates the next time you update your client's list.

These bots download the mod, extract any embedded metadata they find, and combine it with the release information to produce new entries in the CKAN index.

## What is the BootKAN?

The BootKAN is a set of files that the NetKAN bots use by default if they can't find any embedded metadata in the downloaded mod. This was originally used as a boot-strapping mechanism to get the CKAN started, but is now a recommended way of indexing mods *without* needing to make a new release.
