# Coding guide and workflow

## Workflow

Please submit pull requests to the KSP-CKAN repo, rather than committing directly. This means at least one other person gets to review your code for obvious mistakes before it goes through.

## Style

In general, for the CKAN we use:

- `MethodsLikeThis()`
- `ClassesLikeThis { }`
- `attributes_and_vars_like_this`
- 4 space indent
- <s>K&R braces</s> Those funny Microsoft braces all the IDEs love.
- Prefer `internal` methods over `private` ones. Internal ones can be tested.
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

## Mac

Help us, Mac users! How do you get started with mono development?

## Windows

Help us, Windows users! How do you get started with Mono/.NET development?
