# Troubleshooting

This page will supply you with basic troubleshooting advice to get CKAN running on the off chance that it doesn't work out of the box as well as attempt to answer some frequent questions seen on irc.

## CKAN won't start

*If you are on an OS X or Linux system first of all make sure that you have the latest version of Mono which is available [here](http://www.mono-project.com/download/)

*Try redownloading the ckan.exe and running it again. The file can be found [here](https://github.com/KSP-CKAN/CKAN/releases)

*Put the ckan.exe inside your KSP root directory and try running it from there if you aren't already doing so

## I have a very fast broadband connection but files are downloading extremely slow
This can be due to many reasons: 

*If you are installing very many or large mods at once the supplier of those mods might throttle your download speed (this is known to sometimes happen while downloading many mods at once from Github repositories). Since CKAN cache all your finished downloads it can at times help to cancel the download, wait a few minutes and then try again. You will not have to redownload finished downloads from the previous session.

*Some mod developers use their own hosting solutions which might have slower upload or be under heavy load. You can see what sources CKAN download mods from in the installation window during the installation process.

## I get errors when I attempt to download mods
All mods you download through CKAN are hosted on pages outside of CKANs control. These include Kerbalstuff, Github and a variety of more or less private solutions. If a mod repeatedly fail to download the page supplying it might be down. If you get many failed downloads in a short time a good first step is to check if www.Kerbalstuff.com is up since that is one of the primary suppliers of mods through CKAN.

## I want the newest version of mod X but CKAN only provide the previous one
CKAN employ bots to regularly check for updates of the indexed mods. Sometimes this doesn't work as good or fast as one might hope. As a standard you will be able to see the update within hours of it hitting the repository the bots check for info (normally Github or Kerbalstuff). Some mods are maintained via other solutions and if that is the case it might be longer before CKAN indexes the new version. If you have seen a mod go without updates for a prolonged period of time even though a new version is available please [tell us](https://github.com/KSP-CKAN/CKAN-support/issues).