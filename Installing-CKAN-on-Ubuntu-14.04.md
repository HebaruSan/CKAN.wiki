* Fetch and build Mono 3.10 (Ubuntu's mono is very outdated as of 17/12/2014). As an alternative, if you wish to use Ubuntu's package manager to keep Mono updated to the current stable version, follow [these instructions from the Mono project instead](http://www.mono-project.com/docs/getting-started/install/linux/).
```
# install required packages first
sudo apt-get -y install build-essential

# install mono dependencies
sudo apt-get install mono-complete

# extract Mono source
wget http://download.mono-project.com/sources/mono/mono-3.10.0.tar.bz2
tar -xvf mono-3.10.0.tar.bz2
rm mono-3.10.0.tar.bz2
cd mono-3.10.0/

# compile and install Mono
./configure --prefix=/usr/local
make
sudo make install
/usr/local/bin/mono --version
# should be 3.10 now
```

* Import certificates
```
mozroots --import --ask-remove
```

* Download libcurl4-openssl-dev using `sudo apt-get install libcurl4-openssl-dev`

* Download the latest version of ckan.exe from https://github.com/KSP-CKAN/CKAN/releases

* Run ckan
```
/usr/local/bin/mono ckan.exe
```

*NOTE: On some systems CKAN might present an error/warning about not being able to set x locale modifiers. This can be fixed by running `/usr/local/bin/mono LC_ALL=en_US.UTF-8 mono ckan.exe`*