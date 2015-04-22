Due to Travis not being flexible enough (and also very slow), me and hakan have setup a Jenkins server that tracks PRs and also builds CKAN/ NetKAN from master. It works pretty much the same as Travis except it's a lot faster, more reliable and configurable.

The following repositories are tracked for changes. All PRs will be built and you will see the build result the same way it was with Travis.

CKAN-core
CKAN-cmdline
CKAN-GUI
CKAN-netkan
CKAN-meta
NetKAN
The server itself is at http://ci.ksp-ckan.org, you can login using your GitHub account.
The latest ckan.exe can be found here.
Latest netkan.exe is here.
You can follow the Jenkins build logs in #ckan-jenkins at irc.esper.net.
All CKAN/ NetKAN merges get automatic releases in the CKAN-nightly repo.

The replacement for .travis.yml comes in the form of a simple bash script associated with each project called build.sh.

What works?

Pretty much everything
NUnit tests
PRs are tracked and reported on
PRs to the NetKAN PR will be inflated with the latest netkan.exe and installed with the latest ckan.exe (hooray!)
PRs to the CKAN-meta PR will be installed with the latest ckan.exe
What's doesn't?

All tests that use 'prove' are not implemented, need @pjf 's help on this one
Final verdict => from PR to build in 15 seconds instead of 5 minutes.