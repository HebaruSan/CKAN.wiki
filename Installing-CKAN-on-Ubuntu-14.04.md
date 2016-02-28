* Install Mono.
```
Follow the instructions on http://www.mono-project.com/docs/getting-started/install/linux
The version on Mono on the Ubuntu repositories is out of date and will not run CKAN properly.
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
* On some systems CKAN might present an error/warning about not being able to set x locale modifiers. This can be fixed by running `/usr/local/bin/mono LC_ALL=en_US.UTF-8 mono ckan.exe`*