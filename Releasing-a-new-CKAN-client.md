# Process

1. Make a new branch off `master` that will become the basis of the new release. Call it `release-vx.x`.
1. Bugfixes (only) should go to the release branch. Features and architecture changes should go to dev as normal.
1. Periodically merge the release branch into master. This means we minimise our chance of regressions later on, where a bug is fixed in stable, but not in dev.
1. Before release, review the use of `IsStable` and `#if` sections. Do we really want those?
1. [Make a release](https://github.com/KSP-CKAN/CKAN/releases).
1. Tell the world!

[Travis-ci](https://travis-ci.org/KSP-CKAN/CKAN/) is a magical pony that will build, test, and attach the executable for you. This may take a minute or two.

New bug fixes should go to the oldest branch we still support (the currently released "stable" client), which then gets merged down into our current pre-release and master.