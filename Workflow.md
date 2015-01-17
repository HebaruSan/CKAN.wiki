# Setting up the environment (Forking).

The best way to work on the CKAN project is to fork the project and clone it from your own github account. The project is split into sub-repositories consisting of:
* [CKAN-core](https://github.com/KSP-CKAN/CKAN-core/fork)
* [CKAN-cmdline](https://github.com/KSP-CKAN/CKAN-cmdline/fork)
* [CKAN-GUI](https://github.com/KSP-CKAN/CKAN-GUI/fork)

Start by forking each sub-project. If you only wish to work on a specific sub-project you can skip the others, but you will then have to manually clone them. The following assumes you have forked all of the sub-projects mentioned above. To fork the projects, you can click on the names in the list above.

Go to the folder you have created, and clone each of the projects from your github account.
```bash
> git clone git@github.com:github-user-name/CKAN-core.git
> git clone git@github.com:github-user-name/CKAN-cmdline.git
> git clone git@github.com:github-user-name/CKAN-GUI.git
```

Then add CKAN as a remote upstream (using HTTPS to prevent accidental pushes) for each of the sub-projects. Starting with CKAN-core, go into the folder and execute:
```bash
> git remote add upstream https://github.com/KSP-CKAN/CKAN-core.git
```
Next, go to the folder for CKAN-cmdline
```bash
> git remote add upstream https://github.com/KSP-CKAN/CKAN-cmdline.git
```
Finally, go to the CKAN-GUI folder
```bash
> git remote add upstream https://github.com/KSP-CKAN/CKAN-GUI.git
```

# Keeping up to date (Pulling)

To keep your forked sub-projects up to date is pretty straight forward from here on out. For each sub-project, run the following after switching to your master branch:
```bash
> git fetch upstream
> git merge upstream/master
> git push origin master
```

This will pull the changes from upstream (the CKAN repositories), merge them into your master branch, and push the changes to your github fork.

# Working on the code (Branches).
Try to create a branch for each feature/issue you work on. This allows for separate pull requests for each feature/issue.
```bash
> git checkout -b 999_fix_thing
Switched to a new branch '999_fix_thing'

> git commit thing.pl -m "I'm fixing a thing - closes #999"
[999_fix_thing 1dacc06] I'm fixing a thing - closes #999
 1 file changed, 1 insertion(+)
 create mode 100644 thing.pl

> git push origin 999_fix_thing 
Counting objects: 3, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 305 bytes | 0 bytes/s, done.
Total 3 (delta 1), reused 0 (delta 0)
To git@github.com:github-user-name/CKAN-project.git
   baad2a2..1dacc06  999_fix_thing -> 999_fix_thing
```

# Compiling

## Linux, command-line
Go to the folder containing all the sub-projects and create a new file called ```build.sh```

Paste the following code into the file:
```
#!/bin/sh
xbuild CKAN-core/CKAN-core.sln
xbuild CKAN-cmdline/CKAN-cmdline.sln
xbuild CKAN-GUI/CKAN-GUI.sln

nunit-console --exclude=FlakyNetwork CKAN-core/Tests/bin/Debug/Tests.dll
nunit-console --exclude=FlakyNetwork CKAN-GUI/Tests/bin/Debug/Tests.dll

chmod a+x CKAN-core/packages/ILRepack.1.25.0/tools/ILRepack.exe
CKAN-core/packages/ILRepack.1.25.0/tools/ILRepack.exe /target:exe /out:ckan.exe CKAN-cmdline/bin/Debug/CmdLine.exe CKAN-cmdline/bin/Debug/CKAN-GUI.exe CKAN-cmdline/bin/Debug/ChinhDo.Transactions.dll CKAN-cmdline/bin/Debug/CKAN.dll CKAN-cmdline/bin/Debug/CommandLine.dll CKAN-cmdline/bin/Debug/ICSharpCode.SharpZipLib.dll CKAN-cmdline/bin/Debug/log4net.dll CKAN-cmdline/bin/Debug/Newtonsoft.Json.dll
```
Executing this file will build each sub-project, run the testcases (There is at the time of writing this no tests for the cmdline), and packages the result into ```ckan.exe```.

# Testing

Use `NUnit` to test the compiled code. This is an important step to perform before pushing code to the main repository or submitting a pull request.

## Linux, command-line

`NUnit` is accessible via `nunit-console`. To run the test cases, execute
```bash
> nunit-console /path/to/sub-project/Tests/bin/Debug/Tests.dll 
NUnit-Console version 2.6.0.0
...
Tests run: 78, Errors: 0, Failures: 0, Inconclusive: 4, Time: 3.714873 seconds
  Not run: 0, Invalid: 0, Ignored: 0, Skipped: 0
```