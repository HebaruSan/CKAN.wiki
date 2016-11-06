* Install Mono.

First, follow the instructions on [the Mono-Project Getting Started page](http://www.mono-project.com/docs/getting-started/install/linux) to add the mono-Project repository (the version of Mono on the Ubuntu repositories is out of date and will not run CKAN properly). Then,
```
sudo apt-get update
sudo apt-get install mono-complete
```

* Import certificates
```
mozroots --import --ask-remove
```

If you get "Couldn't retrieve the file using the supplied information." as an error then try,
```
wget -q 'http://mxr.mozilla.org/seamonkey/source/security/nss/lib/ckfw/builtins/certdata.txt?raw=1' -O "/tmp/certdata.txt"
mozroots --import --ask-remove --file /tmp/certdata.txt
```

* Download libcurl4-openssl-dev
```
sudo apt-get install libcurl4-openssl-dev
```

* Download the latest version of ckan.exe from https://github.com/KSP-CKAN/CKAN/releases

* Run ckan
```
mono ckan.exe
```
(If that doesn't work, try adding `/usr/local/bin/` to `mono`.)

### Notes:
* On some systems CKAN might present an error/warning about not being able to set x locale modifiers. This can be fixed by running `/usr/local/bin/mono LC_ALL=en_US.UTF-8 mono ckan.exe`*