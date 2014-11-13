# Process

1. Make a new branch off `master` that will become the basis of the new release. Call it `release-vx.x`.
1. Bugfixes (only) should go to the release branch. Features and architecture changes should go to dev as normal.
1. Periodically merge the release branch into master. This means we minimise our chance of regressions later on, where a bug is fixed in stable, but not in dev.
1. Before release, review the use of `IsStable` and `#if` sections. Do we really want those?
1. [Make a release](https://github.com/KSP-CKAN/CKAN/releases).
1. Tell the world!
1. New bugfixes continue to go on the `release-vx.x branch`.

[Travis-ci](https://travis-ci.org/KSP-CKAN/CKAN/) is a magical pony that will build, test, and attach the executable for you. This may take a minute or two.

*We need to figure out what to do when we have *multiple* releases running at once. I think we should always target bugfixes into the oldest branch we still support, and merge that down into less stable branches (current pre-release and master).*