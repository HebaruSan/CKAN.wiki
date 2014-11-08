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

# Coding Goals

We'd like the following in our codebase:

- Encourage new contributors.
- Reduce the effort required for code review.
- Reduce [technical debt](http://en.wikipedia.org/wiki/Technical_debt).
- Have a really solid test suite, to provide assurances of code health.
- Have really solid technical documentation, to help new and existing developers alike.

Some ways that we help to achieve this are:

## Code each feature or bugfix on a new branch

Using a separate branch for each issue has numerous advantages. When it comes to making a pull-request, there's less code to review, and corrections are easier to track. When testing, it's easier to isolate bugs as there are fewer commits which introduce them.

You can start a new branch off an existing branch that hasn't been merged, if the new work requires the existing changes. However branching of `master` is preferred when possible, as it means issues in one branch won't hold up other branches waiting to be merged.

It is suggested that branches start with the issue number they address, such as `8_fix_spelling`. If a substantive amount of work is to occur, then consider opening an issue for it first. This lets other developers know what's coming, and also prevents them from possibly embarking on something that duplicates or conflicts with your work.

## Close issues with commits

Github has the ability to [close issues with commits](https://help.github.com/articles/closing-issues-via-commit-messages/), by including a message such as `closes #23` in a commit message. This won't close the commit until it is merged to master.

This means that issues don't remain open when they've been fixed, and conversely ensures that issues don't get closed before they've been 

## Write tests

Even if they're just placeholders. Each class should have a test file associated with it, and each method should have tests written for it when possible. If a method can't be tested, then consider decomposing it into smaller methods which can.

There are lots of examples in the `Tests` project, and the [NUnit Quickstart](http://www.nunit.org/index.php?p=quickStart&r=2.6.3) is a good place to get started.

## Document your code

* While it's ugly, the C# `<summary>...</summary>` syntax works across IDEs, and provides useful feedback to developers as to what a method does. Consider using it whenever possible.

* Use `TODO`, `FIXME`, `XXX` and `NOTE` in comments generously. They can highlight where code needs improvement or attention.

* A lot of work on code happens by people who are low on sleep and not familiar with the entire code-base. Add comments generously to help them know what's going on.

## Throw exceptions generously

If your code encounters a situation that is likely to be an error, you *should* throw an exception. Exceptions make it much easier to find and correct problems that were not considered by the calling code. (Contrast with returning an error value, which is *easily* ignored, and results in hard to find errors later on.)

Our application generated exceptions are called *Krakens* and all inherit from the `Kraken` class (which inherits from Exception). See `Kraken.cs` for what's available.

## Catch exceptions sparingly

Catching exceptions that you expect is a very good idea, but don't catch *all* exceptions, otherwise you may suppress a serious error. `catch (FileNotFoundKraken) { }` is good but merely `catch { }` should be used sparingly, if at all.

## If you need help, ask!

Don't hesitate to ask for assistance if you need it. Our IRC channel (#ckan on irc.esper.net) is a good place to start, but you can also ask in whichever issue is relevant.

## Don't worry about screwing up

These are guidelines only. They're intended to help produce better software, and provider a nicer experience for everyone on the CKAN project, but you're not expected to follow them rigorously. Don't worry if you forget one, or need to bend the rules a little to get things done. We'd rather have your contributions than not have you at all!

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
