User Posts from the FMoviesPlus Plex Forum Thread


***

Hey all, I'm a user of **PlexConnect** to an **ATV3** and I have been suffering "trailers is unavailable" (or something like that) when accessing many of the movies using this plugin (When selecting the source of the Movie - loading the page with the play button). Now as the movies worked without issue using the web interface on my computer, I decided to find a solution in PlexConnect. Here is the fix I used to be able to play back all the movies I've tried:

in your PlexConnect directory, edit the file `assets/templates/Channels/Video.xml`

Find the following lines and copy them to your clipboard.

`onPlay="atv.loadURL('{{URL(key:::PlexConnect=Play_Video&amp;PlexConnectRatingKey={{VAL_QUOTED(ratingKey)}})}}')" onSelect="atv.loadURL('{{URL(key:::PlexConnect=Channels_PrePlay)}}')">`

Then, look for the following lines (likely to be just above those ones you've just copied).

`onPlay="atv.loadURL('{{URL(key:::PlexConnect=PlayVideoChannelsV1)}}')" onSelect="atv.loadURL('{{URL(key:::PlexConnect=PlayVideoChannelsV1)}}')">`

Note replace those two lines with the two you copied to your clipboard.

Restart PlexConnect (may not be required, but it doesn't hurt).

Finally, try to access a movie that previously failed.

I've also attached a modified version of the `Channels/Video.xml`. Just backup your original and copy this version to the `asset/templates/Channels/` directory.


***
