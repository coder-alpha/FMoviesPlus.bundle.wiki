### Wiki for the FMoviesPlus.bundle  

A Plex Plug-in that allows access to High Quality Movies & TV-Series, Documentaries, and Anime.
[FMoviesPlus.bundle](https://github.com/coder-alpha/FMoviesPlus.bundle)  

**NOTE:** The author of this plugin has no affiliation with FMovies, associated sites nor the owners of the content that they host.  

***

  - [Frequently Asked Questions](https://github.com/coder-alpha/FMoviesPlus.bundle/wiki/FAQ)  
  - [![Latest Version](https://img.shields.io/github/release/coder-alpha/FMoviesPlus.bundle.svg?label=Download+Latest+Zip&style=flat)](https://api.github.com/repos/coder-alpha/FmoviesPlus.bundle/zipball)
  - [ChangeLog](https://github.com/coder-alpha/FMoviesPlus.bundle/releases)
  - [Discussion Thread - The new and better
    one...](https://github.com/coder-alpha/FMoviesPlus.bundle/issues/33)
  - [Troubleshooting & Known Issues](https://github.com/coder-alpha/FMoviesPlus.bundle/wiki/Known-Issues-and-Troubleshooting)

-----
**FmoviesPlus Features**:

  - Multiple host sources with multiple-resolution (UHD/HD/SD/3D), multiple genre (Documentary, Anime, Movies and Shows) content!
  - Clean UI
  - Ability to enable DumbKeyboard for individual Search impaired clients
  - An Advance Sort-Search Filter Implementation (try it to know)
  - Displays detailed movie & episode info where available
  - Cache implementation, randomize user-agent to avoid scrape detection
    from anti-bot web servers
  - Fix for temporary SSL issue with certain operating system Plex Media servers.
  - Search & Search Queue
  - Bookmarking
  - Downloading (and adds it to your library with correct name structure for Plex to catalog!)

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

### Channel Info  
**Providers**

Active
01. [FMovies](https://fmovies.to)
02. [G2G](http://xpau.se)
03. [Primewire](http://www.primewire.ag) 
04. [FMovies.io](https://www.fmovies.io)
05. [GoWatchSeries](https://gowatchseries.co)
06. [GoGoAnime](https://gogoanime.io) 
07. [9Anime](https://9anime.to)
08. [3D Online Films](https://3donlinefilms.com)
09. [C Movies HD](http://cmovieshd.net)
10. [Documentary Area](http://documentaryarea.com)
11. [Flixanity](https://flixanity.site) (required login info. set under Prefs.)
12. [IMDb](https://www.imdb.com)

Disabled
01. [YesMovies](https://yesmovies.to) (temp. down - requires updated cloudflare lib.)
02. [YesMovie](https://yesmovies.gg) (temp. down - site slow/520 error)
03. [Ganool](https://ganol.movie) (temp. down - new [site](https://ganool123.com) requires update to Provider plugin code)
04. [TrailerAddict](https://www.traileraddict.com) (temp. down - requires update to Provider plugin code - site bans IP like crazy)
05. [iTunes Movie Trailers](https://trailers.apple.com) (temp. down - requires update to Provider plugin code)
06. <s>ALL-UC</s> (permanently down - website gone)

Note: Please feel free to suggest good reliable websites or contribute code

**Hosts** 
01. [Google](https://google.com/) \[Streaming, Downloading\] 
02. [OpenLoad](https://openload.co) \[Streaming, Downloading\] 
03. [RapidVideo](https://rapidvideo.com) \[Streaming, Downloading\]
04. [Streamango](https://streamango.com) \[Streaming, Downloading\]
05. [Vidcloud](https://vidcloud.icu) \[Streaming, Downloading\]
06. [Vidnode](https://vidnode.com) \[Streaming, Downloading\]
07. Direct (supports multiple file hosts) \[Streaming, Downloading\] 
08. [Mega*](https://mega.nz) \[Downloading*\] (* Requires binary Crypto)
09. [YouTube](https://www.youtube.com) \[Streaming\] 
10. via Generic Playback \[Streaming\] 
11. Many more via the Plex Services Playback \[Streaming\]

**Direct Search (View/Download) under Options > Tools**
1. Using IMDb ID (50 free uses per day are included, additional requires [VideoSpider Account](https://videospider.in/account.php) for API & Secret Key in the `api_key:secret_key` format under Prefs.)
2. Using OpenLoad ID

-----

**Acknowledgements & Thanks**:  
* [mrknow](https://github.com/mrknow) for work on FMovies movie sources routine for Kodi 
* [lambda81](https://github.com/lambda81) for HTTP Request routine for SSL/Alternate lambdalib for Kodi 
* [youtube-dl](https://github.com/rg3/youtube-dl) for previous work on OpenLoad scraper 
* [coryo123](https://forums.plex.tv/discussion/194503) for DumbTools-for-Plex 
* [Twoure](https://github.com/Twoure) for valuable technical insights and suggestions for JS routines
* [mikew](https://github.com/mikew) for SS-Plex the inspiration for the Downloader
* [Pip Longrun](https://github.com/piplongrun) for TrailerAddict API support & other trailer agents
* [JamminR](https://github.com/JamminR) & [OldPapa](https://github.com/Oldpapa) for Documentation & Support
* Parts of the code based/ported from Specto and Exodus (Kodi addons)

-----
[![Donate & Support](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&amp;hosted_button_id=3T3FQDKDZHZ9L)
