# User Posts from the FMoviesPlus Plex Forum Thread


***

## Some important stuff for Non Windows OS PMS Users

I have been aware that the LinkChecker behaves odd on PMS installed on non Windows OS. This was not a big issue by itself until I realized that the new G2G implementation is also affected by this issue and the direct link of the video file cannot be accessed due to SSL error. So, I setup VMs for Mac, Linux (Ubuntu) and FreeBSD and so far did find a solution for Mac and Linux. It seems the PMS distribution is still using unpatched OpenSSL libs. So, I followed the instruction from https://forums.plex.tv/discussion/265701/openssl-errors-when-plex-media-server-tries-to-talk-to-plex-api-or-download-codecs

**WARNING**:

Please be aware you are moving a Plex framework library file out of its location in order to use the OS systems library. If other things stop working in Plex please revert your changes. So far I have not experienced any issues.

**Linux**:

`me@ca:~$ cd "/usr/lib/plexmediaserver"`

`me@ca:/usr/lib/plexmediaserver$ sudo mkdir bkup`

`[sudo] password for me:`

`me@ca:/usr/lib/plexmediaserver$ sudo mv libssl.so.1.0.0 libcrypto.so.1.0.0 bkup`

`me@ca:/usr/lib/plexmediaserver$ sudo service plexmediaserver restart`

**Mac**:

`me@ca:~$ cd "/Applications/Plex Media Server.app/Contents/Frameworks/"`

`me@ca:/Applications/Plex Media Server.app/Contents/Frameworks$ sudo mkdir bkup`

`[sudo] password for me:`

`me@ca:/Applications/Plex Media Server.app/Contents/Frameworks$ sudo mv libcrypto.1.0.0.dylib libssl.1.0.0.dylib bkup`

`me@ca:/Applications/Plex Media Server.app/Contents/Frameworks$ sudo service plexmediaserver restart`

**FreeBSD**:

Still trying to figure out. Probably need to figure a way of installing the system OpenSSL since simply moving the two library files does not allow the PMS to start. Anyone with info. please share.

***
### PlexConnect/ATV3

Hey all, I'm a user of **PlexConnect** to an **ATV3** and I have been suffering "trailers is unavailable" (or something like that) when accessing many of the movies using this plugin (When selecting the source of the Movie - loading the page with the play button). Now as the movies worked without issue using the web interface on my computer, I decided to find a solution in PlexConnect. Here is the fix I used to be able to play back all the movies I've tried:

in your PlexConnect directory, edit the file `assets/templates/Channels/Video.xml`

Find the following lines and copy them to your clipboard.

`onPlay="atv.loadURL('{{URL(key:::PlexConnect=Play_Video&amp;PlexConnectRatingKey={{VAL_QUOTED(ratingKey)}})}}')" onSelect="atv.loadURL('{{URL(key:::PlexConnect=Channels_PrePlay)}}')">`

Then, look for the following lines (likely to be just above those ones you've just copied).

`onPlay="atv.loadURL('{{URL(key:::PlexConnect=PlayVideoChannelsV1)}}')" onSelect="atv.loadURL('{{URL(key:::PlexConnect=PlayVideoChannelsV1)}}')">`

Note replace those two lines with the two you copied to your clipboard.

Restart PlexConnect (may not be required, but it doesn't hurt).

Finally, try to access a movie that previously failed.

I've also attached a modified version of the `Channels/Video.xml`. Just backup your original and copy this version to the `asset/templates/Channels/` directory. https://github.com/coder-alpha/FMoviesPlus.bundle/issues/31


***
