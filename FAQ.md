# Frequently Asked Questions

This page is a wiki; please **be bold** and add new sections or
correct existing ones as you see fit. Don't be afraid about screwing
up, it's *easy* to revert mistakes.

## What is the CKAN

The CKAN is the Comprehensive Kerbal Archive Network. It's a collection
of metadata on which mods are available, which versions of Kerbal Space
Program they work with, where to find them, which mods they depend upon
and conflict with, and how to install them.

## Can't I just go to the forums/Curse/KerbalStuff for that?

If you're a human, yes. However the CKAN makes it possible to install,
manage, and upgrade your mods using automated tools. Installing a mod,
or collection of mods, becomes as easy as ticking some boxes on the
client and hitting "install".

Beause the CKAN knows which version of KSP you're running, and which
mods are needed to support the ones you're installing, you're able
to have much more reliable installs, with much less work.

## How do mods become available via the CKAN?

They need to be indexed. For mods that are distributed through a
site that gives us API access, this can be as simple as writing
a short descriptor file. See [[adding a mod to the CKAN]] for more
information.

## What is the NetKAN?

The NetKAN refers to our bots which automatically update the CKAN
when new releases are detected on the network (such as KerbalStuff
or GitHub). These bots download the mod, extract any embedded metadata
they find, and combine it with the release information to produce
new entries in the CKAN index.

## What is the BootKAN?

The BootKAN is a set of files that the NetKAN bots use by default
if they can't find any embedded metadata in the downloaded mod.
This was originally used as a boot-strapping mechanism to get the
CKAN started, but is now a recommended way of indexing mods *without*
needing to make a new release.

## Will you support Curse?

We would *love* to be able to detect and index new releases from
Curse, but we need an API that we can access to do so. If you're
from Curse, then please
[hop on our IRC channel](http://webchat.esper.net/?channels=ckan), or
[open an issue](https://github.com/KSP-CKAN/CKAN/issues/new),
and say hi!
