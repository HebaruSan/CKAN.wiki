* Fetch and build Mono 3.10 (Ubuntu's mono is very outdated as of 17/12/2014). As an alternative, if you wish to use Ubuntu's package manager to keep Mono updated to the current stable version, follow [these instructions from the Mono project instead](http://www.mono-project.com/docs/getting-started/install/linux/).
```
# install required packages first
sudo apt-get -y install build-essential

* Install mono dependencies
```
apt-get install mono-complete
```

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

* Download the latest version of ckan.exe from https://github.com/KSP-CKAN/CKAN/releases

* Run ckan
```
/usr/local/bin/mono ckan.exe
```