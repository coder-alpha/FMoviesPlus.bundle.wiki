### Wiki for the FMoviesPlus.bundle  

A Plex Plug-in that allows access to High Quality Movies & TV-Series, Documentaries, and Anime.
[FMoviesPlus.bundle](https://github.com/coder-alpha/FMoviesPlus.bundle)  

**NOTE:** The author of this plugin has no affiliation with FMovies, associated sites nor the owners of the content that they host.  


***

  - [![Latest Version](https://img.shields.io/github/release/coder-alpha/FMoviesPlus.bundle.svg?label=Download+Latest+Zip&style=flat)](https://api.github.com/repos/coder-alpha/FmoviesPlus.bundle/zipball)
  - [ChangeLog](https://github.com/coder-alpha/FMoviesPlus.bundle/releases)
  - [Discussion Thread - The new and better
    one...](https://github.com/coder-alpha/FMoviesPlus.bundle/issues/33)
  - [Troubleshooting & Known Issues](https://github.com/coder-alpha/FMoviesPlus.bundle/wiki/Known-Issues-and-Troubleshooting)

-----
**FmoviesPlus Features**:

  - Multiple and Fast sources with some that multiple-resolution (UHD/HD/SD/3D) content
  - External Listing now supports providers including G2G, Primewire,
    YesMovies and many more...
  - Clean, Simple UI
  - Ability to enable DumbKeyboard for individual Search impaired clients
  - An Advance Sort-Search Filter Implementation (try it to know)
  - Displays detailed movie & episode info where available
  - Cache implementation, randomize user-agent to avoid scrape detection
    from anti-bot web servers
  - Fix for temporary SSL issue with certain operating system Plex Media servers.
  - Search & Search Queue
  - Bookmarking
  - Downloading, and add it to your library with correct name structure for Plex to catalog

## Compatibility  
**Plex Media Server:**

  - Windows
  - Linux (Due to PMS issue, may requires SSL option enabled under Channel Prefs.) 
  - Mac (Due to PMS issue, may requires SSL option enabled under Channel Prefs.)
  - QNAP (Most NAS are Linux based) Additional info
    [here](https://github.com/coder-alpha/FMoviesPlus.bundle/wiki/Misc-Info#qnap).

**Plex Clients Tested:**

  - Plex Home Theater
  - Plex/Web
  - Samsung Plex App
  - Roku (As of December 2018, only "[Plex Retro](https://forums.plex.tv/t/update-on-the-new-roku-app/350644)", and "[RarFlix](https://github.com/ljunkie/rarflix/blob/master/README.md)" have ability to use Plug-ins)
  - Android Mobile
  - iOS
  - Chromecast
  - PlexConnect/ATV3 - [Tested and setup instructions
    here](https://github.com/coder-alpha/FMoviesPlus.bundle/wiki/Misc-Info#plexconnect)

-----

Recommended: Installing [UnSupported Services by Twoure](https://github.com/Twoure/UnSupportedServices.bundle)
will allow playback via many other [supported hosts](https://github.com/Twoure/UnSupportedServices.bundle/wiki/Host-list).

-----

#ToDo-CA (need updated)
### Channel Info  
**Providers**
1. [FMovies](https://fmovies.to/) 
2. [G2G](http://xpau.se)
3. [YesMovies](https://yesmovies.to/) 
4. [Primewire](http://www.primewire.ag/) 
5. [ALL-UC](http://www.alluc.ee/)
6. [FMovies.io](https://www.fmovies.io/) 
7. [GoGoAnime](https://gogoanime.io) 
8. [9Anime](https://9anime.to) 
9. More to come... 

**Hosts** 
1. [Google](https://google.com/) \[Streaming, Downloading\] 
2. [OpenLoad](https://openload.co) \[Streaming, Downloading\] 
3. [RapidVideo](https://rapidvideo.com) \[Streaming, Downloading\]
4. [Streamango](https://streamango.com) \[Streaming, Downloading\] 
5. Direct (supports IMDb) \[Streaming, Downloading\] 
6. [Mega*](https://mega.nz) \[Downloading*\] (* Requires binary Crypto)
7. [YouTube](https://www.youtube.com) \[Streaming\] 
8. via Generic Playback: MyCloud \[Streaming\] 
9. Many more via the Plex Services \[Streaming\]

-----

**Acknowledgements**:  
* [mrknow](https://github.com/mrknow) for work on FMovies movie sources routine for Kodi 
* [lambda81](https://github.com/lambda81) for HTTP Request routine for SSL/Alternate lambdalib for Kodi 
* [youtube-dl](https://github.com/rg3/youtube-dl) for previous work on OpenLoad scraper 
* [coryo123](https://forums.plex.tv/discussion/194503) for DumbTools-for-Plex 
* [Twoure](https://github.com/Twoure) for valuable technical insights and suggestions for JS routines 
* Code based/ported from Specto and Exodus (Kodi addons)