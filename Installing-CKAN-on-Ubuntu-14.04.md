* Install Mono.
```
sudo apt-get update
sudo apt-get install mono-complete
```

* Import certificates
```
mozroots --import --ask-remove
```

* Download libcurl4-openssl-dev
```
sudo apt-get install libcurl4-openssl-dev
```

* Download the latest version of ckan.exe from https://github.com/KSP-CKAN/CKAN/releases

* Run ckan
```
/usr/local/bin/mono ckan.exe
```

### Notes:
* Go to the Mono project and add their repository, as per the instructions on http://www.mono-project.com/docs/getting-started/install/linux/ for more recent versions.

* On some systems CKAN might present an error/warning about not being able to set x locale modifiers. This can be fixed by running `/usr/local/bin/mono LC_ALL=en_US.UTF-8 mono ckan.exe`*