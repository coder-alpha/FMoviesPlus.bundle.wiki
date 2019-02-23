### Known issues:  
  - If your PMS has issues with SSL - enable the 'Use Alternate SSL/TLS'
    option under channel prefs.
  - Link Checker does not report correctly on non Windows OS  - [Fix for
    Ubuntu/Mac here](https://github.com/coder-alpha/FMoviesPlus.bundle/wiki/Misc-Info#ssl)
  - If the site is running slow, the Channel will crash when making lot
    of HTTP page requests - enable 'No Extra Info. for Nav. Pages
    (Speeds Up Navigation)' option under channel prefs.
  - If the movie page returns with only the trailer or bookmark options
    - please visit website to confirm and then report here

-----
### Troubleshooting:
**General**  
**ALWAYS** make sure you are on latest version linked from Releases or Wiki.  
Restarting PMS can work wonders too in fixing issues and shoo away the ghosts of Plex :)
Some other simple troubleshooting steps that might be useful.  
- Under Options \> Clear Cache (can solve issues if a bad or old copy of a webpage is in memory)  
- Under Options \> Reset Cookies (can solve bad/old cookie values that might be in memory)  
- If using a browser, Clear browser cache or you can use the Inspect tool (Chrome) and Disable cache which works great after performing the first 2 options.  

**Specific Errors**:  

"Video Unavailable. Error: Video Token Algo" or "Video Unavailable. Error: Unknown error"
- Usually occurs when the the 3rd party web site FMP gathers from algorithm to serve the video link changes. => Make sure you're on the latest FMP version. If you are, try a 'Reset Cookie' & 'Clear Cache' to download new token/code and clear older retrieved links. If issue persists please report on discussion thread linked from Wiki home.

"Video Unavailable. Error: Token"  
- Usually occurs when the session/cloudflare cookie is expired or has issues. 
  - Set Base Site URL under the channel settings/prefs to a different one.
  - If you still see the error try a 'Reset Cookie' & 'Clear Cache' to download new token/code and clear older retrieved links. 
  - If issue persists please report on discussion thread linked from Wiki.  

"Error: The page was not received."  
- The site might be slow to respond. 
  - Give it a few seconds and try again.
  - If you still see the error try a 'Reset Cookie' & 'Clear Cache' to download new token/code and clear older retrieved links. 
  - If issue persists please report on discussion thread linked from Wiki.  

"Channel not responding"  
- This error can occur when using the Plex-Web client for a variety of reasons. The timeout for Plex-web
client is set by Plex for 20 seconds which is often not enough to make certain requests to websites which might need multiple requests to retrieve video information. If the process is not completed within its timeout then you
might see this error.  
This error can also occur:
- when the site has changed its formatting of the webpage served and the channel plugin code cannot cope up with the changes. 
- due to Plex-web caching an incorrect previous response in the browser cache.
=> Give it a few seconds and try again. -- If that does not resolve.
Make sure you're on the latest version ![](https://img.shields.io/github/release/coder-alpha/FMoviesPlus.bundle.svg?style=flat).  
- If you still see the error try a 'Reset Cookie' & 'Clear Cache' to download new token/code and clear older retrieved links. Clear your browser cache and try again.  
- Additionally, you can enable/disable some options under the Channel Prefs/Settings which will reduce unwanted requests being made. Those are:
- "No Extra Info. for Nav. Pages (Speeds Up Navigation)" \- enable it
- "Use LinkChecker for Videos" \- disable it.  
If nothing works then try to visit the site/webpage and confirm it is not being blocked and try the alternate Base Url's under the channel settings/prefs. 
- If issue persists please report on discussion thread linked from Wiki.  


**If All Else Fails**  
This is only recommended if the plugin never worked (could be due to a faulty install) and if the above does not solve then the following steps are to perform a fresh install. 
- Save your Bookmarks via Options \> Tools before doing so. 
You will lose your Recent Watchlist. 
- Use Factory Reset under Options which will clear all stored variables (including Bookmarks,
Recent, and other/all settings). 
- Delete the FMoviesPlus.bundle from your Plex plugins folder. 
- Download a new copy and install.  

[![GitHub issues](https://img.shields.io/github/issues/coder-alpha/FMoviesPlus.bundle.svg?style=flat)](https://github.com/coder-alpha/FMoviesPlus.bundle/issues)  
When reporting issues please include the channel log file  "`com.plexapp.plugins.fmoviesplus.log`"  
\[including numbered ones .1 through .5\]  
Reference Plex Log KB instructions - (<https://support.plex.tv/hc/en-us/articles/201106148-Channel-Log-Files>)
or use WebTools \> Logviewer/Downloader.  
Please make sure to 'Enable Debug' option under the Setting/Prefs and replicate your issues before
providing logs.