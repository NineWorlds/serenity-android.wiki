Welcome to the Serenity for Google TV wiki!

*Serenity for Google TV* is a [Plex Media Server](http://www.plexapp.com/) client.  It is an alternative Google TV application for browsing and playing content served by a plex media server.   This is very much still in development and currently only Direct Play of video content is supported.   Transcoding support may be offered at a later date.   This is an open source project so the code is freely available and can be forked and modified.  Contributions are always welcome from the community.

This is optimized for home use with a large screen TV, it may run on a tablet but it is not optimized for that device.

Compatibility:
-----

* Google TV 2.x or higher
* Tested with Vizio CoStar should work with all Google TV devices as nothing specific from the costar is used.
* Tested with Plex Media Server 0.9.7.11.  Reports that 0.9.6.9 should work, other versions we need help from the community to debug.


Recommended companion apps:

* [aVia Media Player](https://play.google.com/store/apps/details?id=com.videon.android.mediaplayer&feature=nav_result#?t=W251bGwsMSwyLDNd)
* [ViMu Player for Google TV](https://play.google.com/store/apps/details?id=net.gtvbox.videoplayer)

Either of these is needed for playback support.  Currently their is no built in video player and the app passes this off to any app that can play the file.

0.5.0 Available
====

This is the first version that can be used to Browse and Playback TV Shows and Movies. Even though in an Alpha state it is stable enough for daily use.  View the [[ScreenShots]] of the app to see what you can expect.

Download: http://kingargyle.github.com/googletv/serenity/alpha/Serenity-0.5.0.apk

_You will need to sideload this app, it is not available in the playstore_

Report Issues at: https://github.com/kingargyle/plexapp-client/issues

* Full Screen browsing.  Each screen is optimized to make full use of the larger tv screensize and 10ft viewing experience.
* Server Preferences - Plex Media Server IP Address and Port number.  Access either through Menu key, or Settings main menu
* Tested and developed using a Vizio Costar and Plex Media Server 0.9.7.x, other versions may work.
* Implements Movie Browsing and playback through external video player.
  * Works with aVia or ViMu video players for direct play (no transcoding)
* Browse TV Shows, By Season, or All Episodes.
* Implements a very visual but simple interface.  When in Episode or Movie Browsing just Click (enter, OK) the episode/movie you want to watch.
* To leave a screen use the Back key on your remote.
* This program is very graphic intensive and uses the SD card of your device as a cache. Items are cached for up to 7 days.  It is not uncommon for it to use between 80 to 150 meg for the cache.  The caching and downloading of the images happens as needed so it will greatly depend on the size of your collection.

This needs people test it and kick it's tires.  I only have a Vizio Costar to test and develop with so, I need people with other devices to help test this out.  I have tested against Plex Media Server for Linux v0.9.7.11.  If you run into issues please file a bug with the version of plex media server, and the google tv device (model number as well) that you are using.  Please be as descriptive as possible when reporting issues.

For more information about the app and for Open Source projects and Creative Commons Licensed projects used in the application, see the [README](https://github.com/kingargyle/plexapp-client#readme) file.