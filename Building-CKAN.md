Building CKAN from master is very simple, but may be non- obvious to new users. This guide will explain how to build the most recent version of CKAN from source.

## Build Requirements

Build-requirements for the various platforms, including Linux, are [here](https://github.com/KSP-CKAN/CKAN/wiki/Build-Environment).

## Build process

### Build from remote repository
1. Clone the repo:
```
git clone https://github.com/KSP-CKAN/CKAN.git
cd CKAN
```

2. Run cake build script (`.\build.ps1` in the Powershell for Windows):
```
./build
```

### Build in existing repository
1. `cd` to CKAN directory and pull the latest commit:
```
cd path/to/CKAN/
git pull
```

2. Remove _build/ directory, if exists:
```
rm -rf _build/
```

3. Run cake build script (`.\build.ps1` in the Powershell for Windows):
```
./build
```

If nothing failed, the new `ckan.exe` will reside in the `CKAN/_build/` directory. You can also `./build test` to build with NUnit tests.