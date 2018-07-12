<h1><a rel="nofollow" href="https://github.com/coder-alpha/FMoviesPlus.bundle" target='_blank'>FMoviesPlus.bundle</a></h1>  
<font size=4>FMoviesPlus.bundle - High Quality HD Movies & TV-Series</font>
<p>&nbsp;</p>
<strong>NOTE</strong>: The author of this plugin has no affiliation with FMovies and associated sites nor the owners of the content that they host.
<hr>

<img width='256' src="https://raw.githubusercontent.com/coder-alpha/FMoviesPlus.bundle/master/Contents/Resources/icon-fmovies.png" alt="FMoviesPlus" title="FMoviesPlus">
<p><img src="https://img.shields.io/github/release/coder-alpha/FMoviesPlus.bundle.svg?style=flat" alt=""> </p>
<ul>
<li><a href='https://github.com/coder-alpha/FMoviesPlus.bundle/releases'>ChangeLog</a></li>
<li><a href='https://github.com/coder-alpha/FMoviesPlus.bundle/issues/33'>Discussion Thread - The new and better one...</a></li>
</ul>

<hr/>

<p><strong>Features</strong>:</p>
<ul>
<li>Fast Google and Openload sources with HD 1080p content</li>
<li>External Listing now supports providers including G2G, Primewire, YesMovies and more...</li>
<li>Clean, Simple UI and includes DumbKeyboard for Search impaired clients</li>
<li>Ability to enable DumbKeyboard for individual client</li>
<li>An Advance Sort-Search Filter Implementation (try it to know)</li>
<li>Displaying detailed movie & episode info where available</li>
<li>Cache implementation, randomize user-agent to avoid bot response from server</li>
<li>Fix for temporary SSL issue with certain PMS</li>
<li>Search &amp; Search Queue</li>
<li>Bookmarking</li>
</ul>
<strong>Plex Media Server (Server version is 1.3.3.3148):</strong>
<ul><li>Windows</li>
<li>Linux (Due to PMS issue - requires SSL option enabled under Channel Prefs. Also read Work In Progress below for a fix.)</li>
<li>Mac (Due to PMS issue - requires SSL option enabled under Channel Prefs. Also read Work In Progress below for a fix.)</li>
<li>QNAP (Most NAS are Linux based) Additional info <a href='https://github.com/coder-alpha/FMoviesPlus.bundle/wiki/Misc-Info#qnap'>here</a>.</li> 
</ul>

<strong>Plex Clients Tested:</strong>
<ul><li>Plex Home Theater</li>
<li>Plex/Web</li>
<li>Samsung Plex App</li>
<li><a href='https://forums.plex.tv/discussion/comment/1533452/#Comment_1533452' target='_blank'>Roku 2XS, Roku3</a>, <a href='https://forums.plex.tv/discussion/comment/1535495/#Comment_1535495' target='_blank'>Roku 2 XD</a></li>
<li>Android M (Samsung Galaxy S6)</li>
<li>iOS (Apple iPhone6)</li>
<li>Chromecast - <a href='http://forums.plex.tv/discussion/comment/1356843/#Comment_1356843' target ='_blank'>reported here</a></li>
<li>PlexConnect/ATV3 - <a href='https://github.com/coder-alpha/FMoviesPlus.bundle/wiki/Misc-Info#plexconnect' target='_blank'>Tested and setup instructions here</a>
</ul>

<hr/>

<p><strong>Known issues</strong>: </p>
<ul>
<li>If your PMS has issues with SSL - enable the 'Use Alternate SSL/TLS' option under channel prefs.</li>
<li>Link Checker does not report correctly on non Windows OS - <a href='https://github.com/coder-alpha/FMoviesPlus.bundle/wiki/Misc-Info#ssl'>Fix for Ubuntu/Mac here</a></li>
<li>If the site is running slow, the Channel will crash when making lot of HTTP page requests - enable 'No Extra Info. for Nav. Pages (Speeds Up Navigation)' option under channel prefs.</li>
<li>If the movie page returns with only the trailer or bookmark options - please visit website to confirm and then report here</li>
<li>Links on Google 2 Server may not work on certain clients due to a cookie issue with Plex client - <a href='https://forums.plex.tv/discussion/comment/1296308/#Comment_1296308' target='_blank'>mentioned here</a>. Not yet confirmed, try it with your client. <font color='green'>Edit: This should not be an issue since the mentioned issue affects files hosted on Google drive and is not related to the types of Google server used here.</font></li>
<li>Read the Troubleshooting steps and Work In Progress list below with other issues and for fixes to expect in the next version.</li>
</ul>
<a href='https://github.com/coder-alpha/FMoviesPlus.bundle/issues'><img src='https://img.shields.io/github/issues/coder-alpha/FMoviesPlus.bundle.svg?style=flat' alt='GitHub issues'><a name='logs'></a>
When reporting issues please include the channel log file <u>com.plexapp.plugins.fmoviesplus.log</u> [including numbered ones 1 through 5] (<a href='https://support.plex.tv/hc/en-us/articles/201106148-Channel-Log-Files' target='_blank'>https://support.plex.tv/hc/en-us/articles/201106148-Channel-Log-Files</a>) or use WebTools > Logviewer/Downloader. Please make sure to 'Enable Debug' option under the Setting/Prefs and replicate your issues before providing logs.

<hr/>
<p><strong>Future development</strong>: </p>
<u>Work In Progress</u>:
<ul>
<li>Implement a Download Extras with correct name structure for Plex to catalog</li>
<li>Implement a Download ALL option for Seasons, Extras</li>
</ul>

<u><font color='red'>Under consideration (feedback required)</font></u>:
<ul>
<li>Implement TV-Series shows as SeasonObjects for continuous playback option - not sure if this works in the Channel api but thats the intention. This has been implemented for 'External Listing'.</li>
<li>Feel free to post your suggestions or feature requests.</li>
</ul>

<u>Implemented</u>:
<ul>
<li>Movie summary on thumbnail navigation pages will be available soon. - Implemented with v 0.04 &#10003;</li>
<li>Token issue - Fixed with v 0.05 &#10003;</li>
<li>Season with more than 30 episodes only shows first 30 episodes. - Implemented with v 0.06 &#10003;</li>
<li>Implement SSL web-proxy for compatibility with older PMS - Implemented with v 0.08 &#10003;</li>
<li>Implement a Download video option and add it to your library with correct name structure for Plex to catalog - Implemented</li>
</ul>

<u>Removed from consideration</u>:
~~Implement Movie/TV-Series request feature~~<br/>
~~Implement Movie/TV-Series report issue feature~~<br/>

<hr/>

<a target='install'></a><a name='install'></a>
<p><strong>Installation</strong>: </p>
<ul><li>This channel can be installed via <a rel="nofollow" href="https://github.com/dagalufh/WebTools.bundle">WebTools.bundle</a> or manually follow the directions below.</li>
<li><a data-ipb='nomediaparse' href='https://github.com/coder-alpha/FMoviesPlus.bundle' target='_blank'> Extract zip file downloaded from github <img src="https://img.shields.io/github/release/coder-alpha/FMoviesPlus.bundle.svg?style=flat" alt=""></a> to the Plex Media Server <a rel="nofollow" href="https://support.plex.tv/hc/en-us/articles/201106098-How-do-I-find-the-Plug-Ins-folder-">Plug-ins</a> folder and rename the folder to FMoviesPlus.bundle. Restart Plex Media Server.</li>
<li>Unix based platforms need to <code>chown plex:plex -R FMoviesPlus.bundle</code> after moving it into the <a rel="nofollow" href="https://support.plex.tv/hc/en-us/articles/201106098-How-do-I-find-the-Plug-Ins-folder-">Plug-ins</a> directory <em>(<code>user:group</code> may differ by platform)</em></li>
<li>Recommended: Installing <a href='https://github.com/Twoure/UnSupportedServices.bundle' target='_blank'>UnSupported Services by Twoure</a> will allow playback via many other <a href='https://github.com/Twoure/UnSupportedServices.bundle/wiki/Host-list' target='_blank'>supported hosts</a>.</li>
</ul>

<b>Note</b>: Fix linkchecker on non Windows OS - <a href='https://forums.plex.tv/discussion/comment/1483794/#Comment_1483794'>Read here</a>

<b>Note</b>: This channel plugin has a number of its own plugins and libraries which can take from a few seconds to a couple of minutes to Initialize after Installation or whenever PMS is restarted.

##`Binary files installation for OpenLoad and Mega support`
Binary files can be download from <a href='https://mega.nz/#F!0vpCyR6D!k22xi7k0hQCm1-LGWOHuGg'>here with instructions on installation.</a>.
<b>Note</b>: Since these binaries are not distributed with the Channel code, anytime you update the Channel version using WebTools/UAS or manually the binary files will need to be installed again as well.

Once installed then follow the instructions below to set their options:

- <u>PhantomJS</u>
-- Enable Use OpenLoad and PhantomJS under the Channel Settings. Using the client you are using for playback navigate to FMoviesPlus > Options > Device Options and enable Use PhatomJS. You need to do this for each playback client.
- <u>Cryptodome</u>
-- Ensure you have restarted the Channel and the host Mega is enabled, shows working and has no errors in its display. Some AntiVirus such as Norton seem to flag this library.

##`What are these binary files ?`
- <a href='https://github.com/Legrandin/pycryptodome'>Cryptodome</a> : _PyCryptodome is a self-contained Python package of low-level cryptographic primitives_ 
-- A cryto library required for Host Mega to function. Mega only allows downloading files, not streaming. Currently, G2G and ALL-UC are the only providers that provide links for Mega.
- <a href='http://phantomjs.org/'>PhantomJS</a>: _PhantomJS is a headless WebKit scriptable with a JavaScript API_ 
-- A headless browser that allows opening webpages and extracting the final video url required for playback. Currently, OpenLoad is the only host utilizing this.

<hr/>

<a target='methods'></a><a name='methods'></a>
 New automation routine for reqkey cookie. Details on how to set them up are discussed below. You only need 1 of them. Thanks to @Twoure for both the methods.

##`Note: Important Please read`
As of v. 0.50 (Nov-2017) the site seems to not use the cookie token anymore, though it still has it in its code. I'm going to leave that in the channel plugin code incase it is back. So now resetting cookie wont dump any token code and also Webhook (hook.io) and <u>Node.Js parts of the code are not being used (Automation methods discussed below) and not required</u>. The session/cf cookie is still used so Reset Cookie can still fix cookie related issues.

## `Method 1: Installing a JRE (Java Runtime Engine) like Node.js`
The preferred automation routine for the cookie requires a JRE installed on the PMS machine. There are a few other JRE's that might work as well but I have only tested this with [Node.js](https://nodejs.org/en/ "Node.js"). Once installed restart your PMS and confirm in your channel log if possible and see the following entries to confirm..

    2017-05-16 19:41:23,578 (209c) :  DEBUG (core:566) - Finished loading plug-in code
    2017-05-16 19:41:26,500 (209c) :  INFO (logkit:16) - execjs loaded from v1.1.0
    2017-05-16 19:41:26,500 (209c) :  INFO (logkit:16) - execjs using engine: Node.js (V8)

Then navigate to the Reset Cookie and try a video and check if you are still getting the token error.

## `Method 2: Using a webhook url - please fork the one below and use your own`
The other automation method (primarily where JRE cannot be installed) utilizes a website to run a small script to decode (similar to the manual process using jsfiddle). It is limited to 1000 request per month with their free plan so I request everyone to signup for the free account and fork this script [https://hook.io/coder-alpha/test/fork](https://hook.io/coder-alpha/test/fork "https://hook.io/coder-alpha/test/fork") and then enter it under the Channel settings/Prefs
![](https://us.v-cdn.net/6025034/uploads/editor/fn/s921ifavrqw8.png "")
Once you have updated the Settings/Prefs with <u>your</u> webhook-url navigate to Reset Cookie and then try a video and check if you are still getting the token error.

Once you have got one of the above methods working you can set your Cache expiry time to 100 (min.). This will fetch new cookies at that interval. I think the session cookie are valid for 2 hrs.

## `Method 3: Manual method using jsfiddle`
<b>JS Fiddle reqkey cookie value decryption page</b>: https://jsfiddle.net/codyA/cz2zn4h4/embedded/result/ (Video walkthru in Help menu of the plugin/channel)

<hr/>

<a target='info'></a><a name='info'></a>
## `Channel Info`
## `Providers`
1. <a href='https://fmovies.to/'>FMovies</a>
2. <a href='http://xpau.se'>G2G</a>
3. <a href='https://yesmovies.to/'>YesMovies</a>
4. <a href='http://www.primewire.ag/'> Primewire</a>
5. <a href='http://www.alluc.ee/'>ALL-UC</a>
6. <a href='https://www.fmovies.io/'>FMovies.io</a>
7. <a href='https://gogoanime.io'>GoGoAnime</a>
8. <a href='https://9anime.to'>9Anime</a>
9. More to come...

## `Hosts`
1. <a href='https://google.com/'>Google</a> [Streaming, Downloading]
2. <a href='https://openload.co'>OpenLoad</a> [Streaming, Downloading]
3. <a href='https://rapidvideo.com'>RapidVideo</a> [Streaming, Downloading]
4. <a href='https://streamango.com'>Streamango</a> [Streaming, Downloading]
5. Direct (supports IMDb) [Streaming, Downloading]
6. <a href='https://mega.nz'>Mega</a> [Downloading]
7. <a href='https://www.youtube.com'> YouTube</a> [Streaming]
8. via Generic Playback: MyCloud [Streaming]
9. Many more via the Plex Services [Streaming]
<hr/>

<a target='trouble'></a><a name='trouble'></a>
## `Troubleshooting: General` 
Restarting PMS can work wonders too in fixing issues and shoo away the ghosts of Plex :)
Some simple troubleshooting steps that might be useful.

    Under Options > Clear Cache (can solve issues if a bad or old copy of a webpage is in memory)
    Under Options > Reset Cookies (can solve bad/old cookie values that might be in memory)
    If using a browser Clear browser cache or you can use the Inspect tool (Chrome) and Disable cache which works great after performing the first 2 options.
    Restarting PMS can solve issues with variables in memory, including cache and cookies.

This is only recommended if the plugin never worked (could be due to a faulty install) and if the above does not solve then the following steps are to perform a fresh install. Save your Bookmarks via Options > Tools before doing so. You will lose your Recent Watchlist.

    Via WebTool > Unistall & Install
    If you dont have WebTools. Use Factory Reset under Options which will clear all stored variables (including Bookmarks, Recent, and other/all settings). Delete the FMoviesPlus.bundle from your Plex plugins folder. Download a new copy and install.

## `Troubleshooting: Errors`
`Video Unavailable. Error: Video Token Algo` or
`Video Unavailable. Error: Unknown error`

- When the site's algorithm to serve the video link changes. 
=> Make sure you're on the latest version <img src="https://img.shields.io/github/release/coder-alpha/FMoviesPlus.bundle.svg?style=flat" alt="">. If you still see the error try a 'Reset Cookie' & 'Clear Cache' to download new token/code and clear older retrieved links. If issue persists please report on <u>this</u> thread.

`Video Unavailable. Error: Token`
- When the session/cloudflare cookie is expired or has issues. 
=> Set Base Site URL under the channel settings/prefs to fmovies.is.
If that does not resolve. Make sure you're on the latest version <img src="https://img.shields.io/github/release/coder-alpha/FMoviesPlus.bundle.svg?style=flat" alt="">. If you still see the error try a 'Reset Cookie' & 'Clear Cache' to download new token/code and clear older retrieved links. If issue persists please report on <u>this</u> thread.

`Error: The page was not received.`
- The site might be slow to respond.
=> Give it a few seconds and try again.
If that does not resolve. Make sure you're on the latest version <img src="https://img.shields.io/github/release/coder-alpha/FMoviesPlus.bundle.svg?style=flat" alt="">. If you still see the error try a 'Reset Cookie' & 'Clear Cache' to download new token/code and clear older retrieved links. If issue persists please report on <u>this</u> thread.

`Channel not responding`
- This error can occur when using the Plex-Web client for a variety of reasons. The timeout for Plex-web client is set by Plex for 20 seconds which is not enough to make certain requests to websites which might need consecutive requests to retrieve a page/video. If the process is not completed within its timeout then you might see this error. This error can also occur when the site has changed its formatting of the webpage served and the channel plugin code cannot cope up with the changes. This error can also happen due to Plex-web caching an incorrect previous response in the browser cache.
=> Give it a few seconds and try again.
-- If that does not resolve. Make sure you're on the latest version <img src="https://img.shields.io/github/release/coder-alpha/FMoviesPlus.bundle.svg?style=flat" alt="">. If you still see the error try a 'Reset Cookie' & 'Clear Cache' to download new token/code and clear older retrieved links. Clear your browser cache and try again.<br/>
-- Additionally, you can enable/disable some options under the Channel Prefs/Settings which will reduce unwanted requests being made. Those are `No Extra Info. for Nav. Pages (Speeds Up Navigation)` - enable it & `Use LinkChecker for Videos` - disable it.<br/>
-- If nothing works then try to visit the site/webpage and confirm it is not being blocked and try the alternate Base Url's under the channel settings/prefs. If issue persists please report on <u>this</u> thread.

<hr/>

<a target='ack'></a>
<strong>Acknowledgements</strong>:<br>
* [mrknow](https://github.com/mrknow) for work on FMovies movie sources routine for Kodi
* [lambda81](https://github.com/lambda81) for HTTP Request routine for SSL/Alternate lambdalib for Kodi
* [youtube-dl](https://github.com/rg3/youtube-dl) for previous work on OpenLoad scraper
* [coryo123](https://forums.plex.tv/discussion/194503) for DumbTools-for-Plex
* [Twoure](https://github.com/Twoure) for valuable technical insights and suggestions for JS routines

Code based/ported from Specto and Exodus (Kodi addons)
