# Process

1. Create an annotated tag on the master branch of KSP-CKAN/CKAN. `git tag -a ...`
1. Fill in the release notes here.
1. Push to github (`git push --tags`).
1. Go to the [releases page](https://github.com/KSP-CKAN/CKAN/releases) and "edit" the annotated tag to make a release.
1. If github were a magical pony, it would automatically pre-fill the release notes. *If anyone knows how to turn github into a magical pony, please document that here.*
1. If github isn't a magical pony, fill in the release notes again.
1. Build the CKAN executable (`bin/build`), check the version (`ckan version`) and upload.
1. Tell the world!

# Discussion

## Why do I need an annotated tag?

The build system relies upon *annotated tags* to make sure that `ckan version` display a sensible version. For example, the version for 0.04 is `v0.04-0-g06307a1`. This lets us know the version being used, the number of commits since that version (indicating a dev release), and the actual commit it was built from itself (prefixed with a `g` for `git). This format is produced by `git describe --long`.

## How do I get github to use the annotated tag contents as release notes.

No idea. When you find out, please edit this wiki so the rest of us will know. It seems like something that should be possible.