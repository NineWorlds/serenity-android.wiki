<img src="https://lh3.googleusercontent.com/-lHejTikqvz4/URvZGfEGojI/AAAAAAAADtM/YnxXIVoBye8/s331/serenity_logo2.png" alt="Serenity for Google TV" align="right" width="250" height="250" style="margin-right:10px;" /> **Welcome to the Serenity for Google TV wiki!**

*Serenity for Google TV* is a [Plex Media Server](http://www.plexapp.com/) client.  It is an alternative Google TV application for browsing and playing content served by a plex media server.   This is very much still in development and currently only Direct Play of video content is supported.   Transcoding support may be offered at a later date.   This is an open source project so the code is freely available and can be forked and modified.  Contributions are always welcome from the community.

This is optimized for home use with a large screen TV, as of 0.7.1 it will run on a tablet/phone but it is not optimized for those devices.

View the [[ScreenShots]] of the app to see what you can expect.

##### Table of Contents

* [[License]]
* [[Contributing]]
* [[Downloads]]
* [Compatibility](#compatibility)
* [APK Downloads](#downloads)
* [Bug Report](#bugreports)
* [Recommended Apps](#recommendedapps)

* [Donations](#donations)


<a name="donations"/>
Donations:
----
Donations to the project are appreciated.  This is a project developed as a hobby.  While this is open and free software, it does take time to develop.  A portion of the money after all PayPal fees will go to support the <a href="http://www.chaanimalshelter.org/">CHA Animal Shelter of Columbus, OH</a>.  Donations to this project is not tax deductible.  You may also donate directly to the CHA Animal Shelter through their website.

<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=W7GSTC8G3966N"><img alt="" border="0" src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif"></a>

<a name="compatibility"/>
Compatibility:
-----

* Google TV 2.x or higher
* Android 3.2 or higher for tablets
* Test with the following devices:  Logitech Revue, LG, Vizio Costar, and Sony GTV devices.  Others should work as well.
* Nexus 7 running Android 4.2.1
* Tested with Plex Media Server 0.9.7.11, 0.9.7.7, 0.9.7.3.  Reports that 0.9.6.9 should work, other versions we need help from the community to debug.

**Note that some users are reporting issues when trying to install after downloading using the Google TV internal chrome web browser.  Try downloading from a PC and using FTP or a usb stick to put the apk on the device.  Then use an app like ES File Explorer to install the APK.**

<a name="recommendedapps"/>
Recommended companion apps:
----

* [aVia Media Player](https://play.google.com/store/apps/details?id=com.videon.android.mediaplayer&feature=nav_result#?t=W251bGwsMSwyLDNd)
* [ViMu Player for Google TV](https://play.google.com/store/apps/details?id=net.gtvbox.videoplayer)
* [MX Player](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.ad&hl=en) recommended for use on a Tablet as an external player.
* [ES File Explorer](https://play.google.com/store/apps/details?id=com.estrongs.android.pop) for installing the APK.

You can also use the Internal player which provides additional On Screen Display information.  External player is recommended for Tablets because of limited codec support on most of those devices.

<a name="bugreports"/>
Reporting Bugs:
---

*You need to know your plex media server's local ip address*.   Serenity uses this to access the server and if it is wrong, the only menu item that will show will be the Settings menu.   To test that you have the correct IP address, you can open the Plex Media Server's web application in your browser.  If your ip address was 192.168.0.108 for example, you can access the web application by entering the following url:

http://192.168.0.108:32400/web

Replace the ip address with your ip address and if the web app comes up that is the IP address to use when setting up Serenity.

When reporting bugs please provide the output of the following URLs, particularly the Server Version you are using as this will help us debug why menu items are not displaying:

http://192.168.0.108:32400/servers

I also need from the following URL what it says under type:

http://192.168.0.108:32400/library/sections

Replace the 192.168.0.108 with the IP Address for your server.  If possible include the RAW XML output as we can then add these to integration and regression tests.

In addtion for movies and tv shows, we need information from the all section.   Assuming your movies are in key 1, the following will return the information:

http://192.168.0.108:32400/library/sections/1/all

In the bug report you can keep the XML intact by indenting it 5 spaces.

<a name="downloads"/>
Downloads:
-----

0.7.1 Available
====

Download: http://kingargyle.github.com/googletv/serenity/alpha/Serenity-0.7.1.apk

This is a bug fix release, and one special item.

* Fix Aspect Ratio on LG TVs. Issue #12
* Fix issue with TV Shows causing Force Closes when they are missing metadata.  Issue #13

**The special item is that this version can also be sideloaded onto Tablets or Phones.  It is not optimized for those environments but it does run.  When running on a phone or tablet, the app prefers to use an external video player (i.e. like MX Player).  This may also work on the various Android USB sticks.  This is very experimental, and the main focus is still Google TV.**

0.7.0 Available
====

Download: http://kingargyle.github.com/googletv/serenity/alpha/Serenity-0.7.0.apk

* Fix Force Close issue with OSD display and pressing Back button.
* Speed up screen drawing, reduce needless screen refreshes.
* Screens now remember their position in galleries and don't restart from beginning if coming back into a screen or from playing a video.
* Add ability to filter by Category and Secondary categories for Movies.
* Possible fix for aspect ratios on LG tvs.


0.6.2 Available
====

This is primarily a bug fix release.

The on screen display for the internal player can be brought up with the INFO button on the remote.

Download: http://kingargyle.github.com/googletv/serenity/alpha/Serenity-0.6.2.apk

* Fix Issue #9 - Error when loading Movies with multiple media elements
* Refactor Main Menu and Browsing layouts for easier expansion in the future.
* Fix issue with info graphics getting cut off on the left hand side with movie browsing.

0.6.1 Available
====

This is primarily a bug fix release.

Download: http://kingargyle.github.com/googletv/serenity/alpha/Serenity-0.6.1.apk

* Fix issue on some systems where Movies weren't displaying
* Fix issue with duration counters in Internal Video Player not displaying correctly.
* New Icon/Logo for the app.


0.6.0 Available
====

Download: http://kingargyle.github.com/googletv/serenity/alpha/Serenity-0.6.0.apk

* Added some debugging dialogs to help detect connectivity issues.
* Issue #5 which was causing some menus to no appear for some users.
* Add Summary information for tv shows/movies
* Add Title for tv show/movie
* Remove needless Playing textview
* Expanded Summary field and adjust text size.
* Tie OSD to INFO key use it to Hide and Show it.
* Pause/Play from remote
* Seek via mouse pad adjust slider
* Option in preferences to use internal or external player

All videos are played via Direct Play, no transcoding happens.  So Vizio CoStar owners with AC3 or DTS audio tracks in their shows or movies and no AVR to do decoding, sorry not for you yet.  The TV Show and Movie Browser will let you know though if there is a Dolby Digital or DTS soundtrack so you are forewarned ahead of time.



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

<a title="web analytics" href="http://statcounter.com/"
target="_blank"><img
src="http://c.statcounter.com/8703312/0/f6eb1cb3/1/"
alt="web analytics" style="border:none;"></a>