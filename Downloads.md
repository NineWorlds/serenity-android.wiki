<img src="https://lh6.googleusercontent.com/-7G2vWwGZwGQ/USKNwDB_tPI/AAAAAAAADv4/4a1BCvIF8r0/w701-h395-o-k/IMAG0840.jpg" width="600" height="300"/>

Consider Donating to help fund further development.  A portion of all donations will go to the [CHA Animal Shelter](http://www.chaanimalshelter.org/).

<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=W7GSTC8G3966N"><img alt="" border="0" src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif"></a>

Serenity is a Plex Media Server client for Google TV and Android Tablets. 

<a href="https://play.google.com/store/apps/details?id=us.nineworlds.serenity">
  <img alt="Get it on Google Play"
       src="https://developer.android.com/images/brand/en_generic_rgb_wo_45.png" />
</a>

This project is in the [google play store](https://play.google.com/store/apps/details?id=us.nineworlds.serenity).  It retails for $1.99 USD, but for those that want to test drive the app before purchase, or for whatever reason can't purchase the app from the play store.  You can download it here and install it manually.  No need pirate it as you have a free option to get the exact same app.  The only difference is the certificate that the app is signed with.  The ones downloaded here are mainly development snapshots, and the certificate expires in 2 years.  For those that want to make enhancements, the source code is available and you can build the app yourself.

If downloading and installing manually, please make sure you have "Allow Unknown sources checked" in your devices settings.  

**Note:** The free version here is signed with a different certificate than the one in the google play store. If you want to install the version from the play store, uninstall the sideloaded version first. The apps are the same, just signed with different keys, and you get automatic updates from the play store. Play store versions up fund future development or consider donating.

This application is best optimized for 7inch or larger screens, and is ideally used on a Google TV device.

If you don't purchase from the play store, consider a donation to help fund further development.

Plex Media Server Permissions
----

* Authorization for any IP Address on the local area network to access Plex Media Server
* If you are using [MyPlex](http://wiki.plexapp.com/index.php/MyPlex), see our [[MyPlex]] page on how to get this working.

Application Permissions
----

The app requires the following permissions:

* Internet - So that it can access the Plex Media Server
* Write to External Storage - For caching of downloaded images from the Plex Media Server.
* Access Network State - See Internet permission.

**Note:** This app makes use of Google Analytics Mobile for error reporting and analytics.  The analytics information is limited to what device and how many people are using what version of the app.  We do not share this information with others.

1.3.3-M1 Available
====
This is a development snapshot of the 1.3.0 series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.3.3-M2.apk

Features and Improvements:
* Preference setting to toggle Animations on and off
* Fade In the background for the Main Menu items.
* Fade In the background for fan art on Movies and TV Shows
* Emphasise the Selected Poster better (shrink the other posters by 25%)

All of these can be toggled through the preferences and only the Main Menu background animation is on by default.  All animations are user select-able, so if you find things slower, just turn off the animation.


1.3.3-M1 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.3.3-M1.apk

Features and Improvements:
* Enable scrolling animations for Google TV devices when browsing Movies and TV Shows in detail view.
* Resume offset displayed when dialog prompts for resume of playback. (1.3.2)
* General UI clean ups and more holo theme incorporation (1.3.2)
* Fix for TV Shows with no ratings causing Force Close (1.3.1)


1.3.0-M5 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.3.0-M5.apk

Features and Improvements:

* Ability to Play tracks randomly from an album.
* Skip Tracks (forward and backwards)
* Remote response for skipping tracks
* Ability to have Serenity choose and play subtitles automatically.
* New context menu for Episodes to allow quick navigation back to a particular season. Enabled during OnDeck, Recently Added, and Recently Viewed Episodes filters.  Long press the episode.

This is considered a release candidate and has all functionality that the final release for 1.3.0 will contain.  Only major bug reports will prevent the release of 1.3.0.

1.3.0-M4 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.3.0-M4.apk

Features and Improvements:

* Play all tracks in an album.  Select a track, and when it ends it starts the next one.
* Seeker Bar now works.
* Respond to Remote buttons on Google TV and other keyboards for Play, pause, fast forward, Rewind during music playback.


This version provides very basic playback support for the Tracks within an album.   The underlying code will be changing and more features will be added in 1.3.0-M4.  The program will only play what is natively supported by your device.  No transcoding of the audio is done.


1.3.0-M3 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.3.0-M3.apk

Features and Improvements:

* Implement ability to play individual tracks in an Album.
* Tablets now have better scrolling performance for the movies, tv shows, and music library.
* Improve performance when rendering background images across devices.

This version provides very basic playback support for the Tracks within an album.   The underlying code will be changing and more features will be added in 1.3.0-M4.  The program will only play what is natively supported by your device.  No transcoding of the audio is done.


1.3.0-M2 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.3.0-M2.apk

Features and Improvements:

* Fix issue on OUYA devices where main menu progress dialog would remain stuck.
* Fix issues on Android tablets that have MX Player installed where it will always try and use MX Player if it is installed on the device.   Will only do so now if the RESUME from Offset preference is checked in the settings. (Issue reported by user).

This is just a minor fix.  If you don't have the above problems no need to download this version.

1.3.0-M1 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.3.0-M1.apk

Features and Improvements:
* MUSIC Library Support - limited to navigation currently.
* Support Navigating Music Library in either Grid View or Poster View by Artist.
* Ratings now shown in detail views for Movies and TV Shows.  Ratings based on information in Plex.
* Options menu now on the Main Menu

Music library support is in very early development.  It is recommended to install the Plex FANTV scanner and set it as the default for Music metadata instead of the lastfm scanner.  Fantv provides better metadata and better background and album images.

1.2.0-M2 Available
====
This is a development snapshot of the 1.1.0 series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.2.0-M2.apk

Features and Improvements:
* Preference setting to allow to force MX Player to use Plex's playback offset position.
* Long click on Posters in Grid View is now supported or movies.
* Fix possible Null Pointer exception when image fails to download.
* Update to Android Universal Image Loader 1.8.4


1.2.0-M1 Available
====
This is a development snapshot of the 1.1.0 series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.2.0-M1.apk

Features and Improvements:
* Add Grid View for Movie browsing.  Ideal for those with large video collections.
* Grid View supports Channel Up/Channel Down (Page Up/Page Down) for scrolling a page at a time.  SHIFT Space and Space do the same thing on the keyboard.
* Set Category filter preference.
* Preference for Poster view for TV Shows instead of Banners.
* Support for SSA/ASS subtitles for internal player.
* Support for MX Player's view offset.  Will update the plex view offset after returning from MX Player.
* Add Studio infographic for Movie and TV Shows.

1.1.0-M2 Available
====

This is a development snapshot of the 1.1.0 series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.1.0-M2.apk

Features and Improvements:
* Playback Subtitles if they are available on both internal and external players.  Only SRT subtitles are suported.  See [Plex Nine Subtitles](http://wiki.plexapp.com/index.php/PlexNine_PMS_Subtitles) for naming format information.
* New video tutorial help option from the main menu.  Press the menu button on your remote to access the tutorial.
* Download manager service has been replaced with a version that can support files larger than 2GB.
* Music and Photo menu items shouldn't display any longer.  These will be added back once support is added for these items.
* Library Names that can not be completely displayed will now scroll Marquee style once selected.

1.1.0-M1 Available
====

This is a development snapshot of the 1.1.0 series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.1.0-M1.apk

Features and Improvements:
* Display show titles along with episode titles on TV Shows Recently Aired, Recently Viewed, and On Deck.
* Added enhanced keyboard short cuts and remote navigation options.  See [[Remote and Keyboard Controls]] for a list of the shortcuts.
* Add Content Rating for TV Shows
* Increase infographic image size for 1080p displays.
* The OSD display is now navigable with the D-PAD.  All controls can be accessed with the remote.
* Additional unit tests around the app.
* Code refactorings and consolidations.

1.0.0-Beta1 Available
====

This version is functionally complete to version 1.0.0 that will be in the play store.  

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.0.0-Beta1.apk

Features and Improvements:
* Improved Image Caching and performance of browing media throughout the application.
* Added About Dialog
* Fix bug with blue background on poster images.

Target date for release is March 20, 2013, so a short beta period.

0.11.0 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-0.11.0.apk

Features and Improvements:
* Ability to Search for Movies.  Press the Search button or select the Search menu option.  On Vizio Co-Stars the search button will bring up the in app search dialog, other devices may only bring up the Global, it is device dependent on how this is implemented.
 * Search Suggestions are provided based on last keywords searched.
 * Only movie titles are searched.
 * Items that match the search criteria are shown in the Movie Browser.
* Changed movie background image.  Image curtesy of the MediaRedux skin from xbmc.
* Episode Filtering now available.   Episodes filter takes you directly to the episode browser.
* Download movies and episodes to external storage device.  Use an external player to play them back.  Access this option by long pressing a movie or episode poster image.  Items are downloaded in background so you can continue to use the app, you will be notified when downloads are complete.
* Ability to select where download videos are stored.  This uses external storage and starts at the root, this is device dependent on how it defines external storage.
* Implement HttpResponseCache to help cache some requests.  May help with performance on large video collections.   Cache is 10meg and uses external storage.


0.10.0 Available
====

**Note**: Due to package naming changes you are recommended to uninstall the prior version.  Depending on how many cached images you have this can take a while.  After uninstalling, you can install this version.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-0.10.0.apk

Features and Improvements:
* Discover Plex Media Servers on the local network. This relies on the DLNA option being enabled on the plex media server.  A new preference setting is available to select the Media server to connect too.
* Packages have been renamed so you should Uninstall prior Serenity applications so you don't end up with duplicate options in your application launcher.
* Long press on a Movie poster to be able to Toggle Watched and Unwatched status.  Note for Vizio CoStar users there is a bug with the Costar Remote where it sends the wrong KeyCode, you can move the mouse pointer over the poster, and then hold down the "-" key on the front of the remote to get the menu option.   Other devices and remote ip controls should work correctly.
* Tablets - Add basic support to use Able Remote as a second screen device.  If you long press the poster, you should get an option to "Play on TV" if you have able remote installed.  The only player that currently works is the aVia Media Player.   Neither Serenity or ViMu seem to respond to the url intent that is passed.  Chrome might work as well depending on video being sent.
* After a video is played and returning to the browser screen, the watched status is updated on the screen.
* User Requested - Increased legibility for Drop Down menus and all screens.  Font sizes have been increased due to user feedback.
* Adds enhanced support for ViMu and MX Player external players.  ViMu enforces direct play of the files, MX Player enforces hardware decoding.  Both players now get sent and display the title of the video being played.
* User Requested - Support for Season and Episode numbers in Summary screens when browsing.  This requires that your TV Shows have this in their file names in the format of SxxExx.  If there are other formats that need to be supported please comment below or open an enhancement request.
* User Requested - Display Data originally Aired when browsing episodes.  


0.9.1 Available
====

Download: http://kingargyle.github.com/googletv/serenity/alpha/Serenity-0.9.1.apk

This is a minor bug fix release that seemed to affect less than 1% of the users.

* Issue #30: Handle Poster or Background image being null.
* Issue #31: Make sure to check that the media player is in a valid state 

You only need to update if you were experiencing force closes in the Player or Browser.

0.9.0 Available
====

Download: http://kingargyle.github.com/googletv/serenity/alpha/Serenity-0.9.0.apk

* Refactor Movie/Episode Browser screen to better display Directors, Genres, Writers, etc.
* Add ability to Filter by Categories for TV Shows.
  *  There is a known issue with filtering by Years.  Plex returns years even though it may not return any content for those years.  We are checking with plex developers on this issue.
  * Episode specific filtering is not implemented yet.  Plex likes to mix the results.
* Fix a couple for close issues where there are no Libraries defined.  Users must add at least one
library.  Currently Serenity does not support Plex Channel Plugins.


0.8.1 Available
====

This is a bug fix release to address a couple force closes.

**Known Issue:** If your plex media server has no Movie or TV Show libraries defined, Serenity will Force Close.  This will be fixed in **0.9.0**.  Currently Serenity only supports Movie and TV Show play back. No Channel, Music, or Photo viewing.

Download: http://kingargyle.github.com/googletv/serenity/alpha/Serenity-0.8.1.apk

* Fix force close while browsing tv shows without a genre.
* Fix force close caused by trying to update the progress metadata while in an illegal play back state.
* Fix keep screen on issue on Tablets.  Screen should now stay on while video is being played with internal player.

0.8.0 Available
====

Download: http://kingargyle.github.com/googletv/serenity/alpha/Serenity-0.8.0.apk

* Respond to Stop key on remotes.
* Force landscape mode for all activities.
* OSD is shown when on touch event is fired on tablets.
* Hide Status Bar on Tablets when playing move and OSD is not shown.
* OSD responds to Tablet touch events.
* Remove title bar of Progress bar for movie retrieval.
* Set version name to 0.8.0.
* Implement skip forward and skip backwards for Remote keys.  This skips in 10 seconds increments.
* Refactor On Screen Display
    * Moves title to the top of the screen.
    * Removes on screen clock.
    * Expands summary to fill entire width of the screen.
    * Adds a poster of the movie/tv series playing to the bottom left
    * Add basic info about the video being played (audio format, video format, etc).
    * Make better use of available space.
* Implemented Progress update of Plex Meta Data for currently playing video.
* Resume or Restart video for previously played videos.
* Update Watch status.
* Network IO moved to background thread.
* Progress Dialogs for video browser activities.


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