# Coding guide and workflow

## Workflow

We use the [fork and pull](https://help.github.com/articles/using-pull-requests/#fork--pull) model of contributions. Please submit pull requests to the KSP-CKAN repo, rather than committing directly. This means at least one other person gets to review your code for obvious mistakes before it goes through.

The best way is to [fork the project](https://github.com/KSP-CKAN/CKAN/fork) and clone it from your own github account:
```
leon@bofh-sider:~/git/ git clone git@github.com:techman83/CKAN.git
```

Then add CKAN as a remote upstream (using HTTPS to prevent accidental pushes):

```bash
master u=!CKAN> git remote add upstream https://github.com/KSP-CKAN/CKAN.git
```

To keep your master up to date is pretty straight foward:
```bash
master u=!CKAN> git fetch upstream
master u=!CKAN> git merge upstream/master
master u+13!CKAN> git push origin master
```

It's also really cool to create a branch for working on specific things and submitting those as pull requests.
```bash
master u=!CKAN> git checkout -b 999_fix_thing
Switched to a new branch '999_fix_thing'

999_fix_thing!CKAN *> git commit thing.pl -m "I'm fixing a thing - closes #999"
[999_fix_thing 1dacc06] I'm fixing a thing - closes #999
 1 file changed, 1 insertion(+)
 create mode 100644 thing.pl

999_fix_thing!CKAN> git push origin 999_fix_thing 
Counting objects: 3, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 305 bytes | 0 bytes/s, done.
Total 3 (delta 1), reused 0 (delta 0)
To git@github.com:techman83/CKAN.git
   baad2a2..1dacc06  999_fix_thing -> 999_fix_thing
```

## Style

In general, for the CKAN we use:

- `MethodsLikeThis()`
- `ClassesLikeThis { }`
- `attributes_and_vars_like_this`
- 4 space indent
- <s>K&R braces</s> Those funny Microsoft braces all the IDEs love.
- Prefer `internal` methods over `private` ones. Internal ones can be tested.
- [the Microsoft C# Coding Conventions](http://msdn.microsoft.com/en-us/library/ff926074.aspx)
- Above all, be consistent, even if it means breaking the above rules.

### Exceptions

Throwing exceptions is encouraged over returning an error status. It's easy for
returned statuses to be ignored by application code, resulting in *very* hard to
track down errors.

Our application generated exceptions are called *Krakens* and all inherit from
the `Kraken` class (which inherits from Exception). See `Kraken.cs` for what's
available.

### Tests

Please, *please* write tests. We're using NUnit.

# Getting Started

The CKAN is coded using C#/Mono 4.0. Free tools exist for all major platforms:

## Ubuntu

Essential: 

* `apt-get install mono-xbuild`

Nice to have:

* `apt-get install monodevelop`

If you'd like a more recent version of MonoDevelop than what's packaged with Ubuntu:

* `sudo apt-add-repository ermshiperete/monodevelop-beta`
* `sudo apt-get install monodevelop-5`

This will place monodevelop betas into `/opt/monodevelop`.

To create a command-line alias for the new monodevelop:

* `echo "alias monodevelop='/opt/monodevelop/bin/monodevelop-launcher.sh" >> ~/.bashrc`

(Alias will only be available in new shells).

## Mac

Help us, Mac users! How do you get started with mono development?

## Windows

Essential:

* IDE (pick one)
  * [Visual Studio Express](http://www.visualstudio.com/downloads/download-visual-studio-vs#d-express-windows-desktop)
  * [SharpDevelop](http://www.icsharpcode.net/OpenSource/SD/Download/)
  * [MonoDevelop / Xamarin Studio](http://monodevelop.com/Download)
* [NUnit](http://nunit.com/index.php?p=download)

Nice to have:

* Visual Studio Pro
  * [ReSharper](https://www.jetbrains.com/resharper/) (free license can be requested for open source projects)
