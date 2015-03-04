Building CKAN from master is very simple, but may be non- obvious to new users. This guide will explain how to build the most recent version of CKAN from source.

*Build Requirements*
* Mono runtime and development tools.
* nunit.

Debian:
```
sudo apt-get install mono-complete nunit-console
```

Other useful packages:
* monodevelop - IDE which can load up the solution and project files.

*1) Clone the neccessary repositories*

```
git clone --depth=1 https://github.com/KSP-CKAN/CKAN-core.git CKAN-core
git clone --depth=1 https://github.com/KSP-CKAN/CKAN-GUI.git CKAN-GUI
git clone --depth=1 https://github.com/KSP-CKAN/CKAN-cmdline.git CKAN-cmdline
```

*2) Build the code*

```
cd CKAN-core
sh build.sh
cd ../CKAN-cmdline
sh build.sh
cd ..
```

If nothing failed, the new `ckan.exe` will reside in the current working directory.

The procedure for building NetKAN is very similar:
```
git clone --depth=1 https://github.com/KSP-CKAN/CKAN-core.git CKAN-core
git clone --depth=1 https://github.com/KSP-CKAN/CKAN-netkan.git CKAN-netkan

cd CKAN-core
sh build.sh
cd ../CKAN-netkan
sh build.sh
cd ..
```