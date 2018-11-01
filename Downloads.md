<img src="https://lh6.googleusercontent.com/-7G2vWwGZwGQ/USKNwDB_tPI/AAAAAAAADv4/4a1BCvIF8r0/w701-h395-o-k/IMAG0840.jpg" width="600" height="300"/>

Consider Donating to help fund further development.  A portion of all donations will go to the [CHA Animal Shelter](http://www.chaanimalshelter.org/).

<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=W7GSTC8G3966N"><img alt="" border="0" src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif"></a>

Serenity is a Plex Media Server client for Google TV, Amazon Fire TV, Android TV and Android Tablets. 

<a href="https://play.google.com/store/apps/details?id=us.nineworlds.serenity">
  <img alt="Get it on Google Play"
       src="https://developer.android.com/images/brand/en_generic_rgb_wo_45.png" />
</a>

<a href="http://www.amazon.com/gp/product/B00H3UBS2O/ref=sr_1_3"><img class="aligncenter size-full wp-image-1034" src="http://intellectualcramps.files.wordpress.com/2013/12/6a0148c71fb71b970c0153901475c3970b-pi.png" alt="6a0148c71fb71b970c0153901475c3970b-pi" width="300" height="100" /></a>


This project is in the [google play store](https://play.google.com/store/apps/details?id=us.nineworlds.serenity).  It retails for $1.99 USD, but for those that want to test drive the app before purchase, or for whatever reason can't purchase the app from the play store.  You can download it here and install it manually.  No need pirate it as you have a free option to get the exact same app.  The only difference is the certificate that the app is signed with.  The ones downloaded here are mainly development snapshots, and the certificate expires in 2 years.  For those that want to make enhancements, the source code is available and you can build the app yourself.

If downloading and installing manually, please make sure you have "Allow Unknown sources checked" in your devices settings.  

**Note:** The free version here is signed with a different certificate than the one in the google play store. If you want to install the version from the play store, uninstall the sideloaded version first. The apps are the same, just signed with different keys, and you get automatic updates from the play store. Play store versions up fund future development or consider donating.

This application is best optimized for 7inch or larger screens, and is ideally used on a Google TV device.

If you don't purchase from the play store, consider a donation to help fund further development.

Emby Media Server Permissions
----

* Users should not require Password or Pin authentication
* Emby Connect is not supported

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

**Note:** This app makes use of Google Analytics Mobile for error reporting and analytics.  The analytics information is limited to what device and how many people are using what version of the app.  We do not 
share this information with others.

2.0.0-M8
====
Download: https://github.com/NineWorlds/serenity-android/releases/tag/v2.0.0-M8

* Bug fix release.
* Fixes periodic buffering indicator when playing video.
* Re-Enables quick navigation (see Keyboard Keys section).
* Game Controller L1 and R2 provide paging support for movies and tv shows.

2.0.0-M6
====
Download: https://github.com/NineWorlds/serenity-android/releases/tag/v2.0.0-M6

* Full support for Emby Media Sever 3.13 or higher.
* Transcoding and Direct Play
* Multiple User login support for Emby Media Servers
* Updated preferences screen
* Toggle Watched Status of videos and series.
* Improved navigation and image animations.
 

2.0.0-M3
====
Download: https://github.com/NineWorlds/serenity-android/releases/tag/v2.0.0-M3

* Implements basic Plex Universal Transcoder Support.  See release notes for more information.
* Implements Exoplayer for internal player.
* AVI files will always be transcoded.
* AC-3 Audio should play on those devices that support it.  Tested with Android TV MiBOX.


What's not working:
* Subtitles
* Old serenity custom Info display, this will be brought back in 2.0.0-M4.
* Seeking within transcoded video files.


2.0.0-M2
====
Download: https://github.com/NineWorlds/serenity-android/releases/tag/v2.0.0-M2

Full release notes at the link above.


1.9.5-M1
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.9.5-M1.apk

* Support for Android Marshmellow Devices
* Updated to latest android support libraries
* Fix force closes due to changes in support libraries.
* Still supports Google TV devices (tested with Sony Google TV)

1.9.3-M1
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.9.3-M1.apk

* Bug fix release to address some force close issues on TV Show browser.


1.9.2-M1
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.9.2-M1.apk

* Updated to latest support and adt-leanback libraries
* Address issue with force closes when activities are forced to be recreated by the OS. Mainly Nexus 10 devices.



1.9.0-M4
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.9.0-M4.apk

* Fix re-creation of activities
* Fix issue when switching between Grid View and Detail view leaving movie title in action bar.

1.9.0-M3
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.9.0-M3.apk

* Support Android TV in App Voice Search
* Improved performance of switching between movie browser views.
* Last selected category is remembered until next restart of the app.
* Numerous under the hood changes to migrate to fragments.

1.9.0-M2
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.9.0-M2.apk

* Fix Android TV Recommendations background images so they display.
* Increase Subtitle size for the internal player
* Default Amazon Fire TV to internal player the first time the app is run.
* Additional Unit tests and code coverage


1.9.0-M1
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.9.0-M1.apk

* Migrate to using Dagger dependency injection library
* Upgrade to latest version of Android Leanback and Android 5.0 support libraries.
* Improved speed of video loading with internal player.
* Reduce overall size of the APK by half.
* Fix bugs found while writing unit tests for Remote key handlers in video playback.


1.8.3-M1
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.8.3-M1.apk

* Fix Toggle Watch Status issue in TV Shows for both Gallery and Grid views.
* Don't crash when running on an unsupported device but show information message.
* Upgrade to Android Universal Image Loader 1.9.3.



1.8.2-M2
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.8.2-M2.apk

* Implement Cross Fade for Movie/TV Show Backgrounds.
* Fix issue where Banner view could be shown instead of Poster View in TV Shows.
* Various bug fixes and tweaks.


1.8.2-M1
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.8.2-M1.apk

* Various bug fixes that could cause Force Closes to occur.
* Long press now consistently brings up Context Menu for items in Gallery or Grid views.
* TV Show and Season Detail views now support wrap around navigation for the bottom Gallery of Images. Must use a D-Pad or Remote control.  This behaves just like the Movies Detail.
* On Screen Display while playing back a video now correctly sends Click events to Pause, FF, and REW on screen buttons when clicked.


1.8.1-M4
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.8.1-M4.apk

* Better Recommendation prioritization for Android TV
* Add Settings navigation option to Main Menu Drawer

This is a release candidate for 1.8.1.


1.8.1-M3
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.8.1-M3.apk

* Fix Recommendation crashes on ADT-1 when no Movies are OnDeck.
* Upgrade to Google Analytics v4
* Add additional unit tests


1.8.1-M2
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.8.1-M2.apk

* Fix possible crash on startup for some ADT-1 devices.
* Fix issue on Google TV v3 devices where Android TV recommendation service would put recommendations in the notification drawer
* Improved YouTube Trailer search.  Should be significantly faster finding initial trailers. Must have a compatible Google Play Services and offical Youtube app on device.
* Only run recommendation engine if Leanback system feature is available.
* New : Preference setting to control if Serenity contributes Recommendations.
* Reduce file size of the apk by about a meg.

1.8.1-M1
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.8.1-M1.apk

* New : Android TV Recommendations for OnDeck.
* New : Preference setting to control if Serenity contributes Recommendations.
* Contributed Recommendations will launch appropriate player based on user preferences. If external
player is used and supports updating meta data in Plex progress and watched status will be updated.
* Recommendations are ranked by how much viewing progress as occurred.
* Leanback Library support.

1.8.0-M3 
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.8.0-M3.apk

* New : Add ability to get to Settings from Slide out Navigation Menu
* New : Add Android TV specific launcher ico
* New : Upgrade Logos to use Material Design styling.
* New : On Screen Display time for the internal player is now configurable.  Default is 5 seconds before it disappears.
* Fix issue with dual progress bars being displayed in Actionbar.

1.8.0-M2 
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.8.0-M2.apk

* Fix actionabar background transparency issues.
* Correctly adjust screen decor when using Overscan compensator
* Do not mark as WATCHED when using an unsupported external player.
* Works on Amazon Fire TV, OUYA, Google TV V2 or higher, Android Tablets 3.2 or higher, and Android TV.


1.8.0-M1 
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.8.0-M1.apk

* Redesign to use DrawerLayout pattern.
* Progress is indicated via Indeterminate Progress Bar in action bar
* Fix issue with Stars being Green instead of Blue.
* Initial Android TV Launcher support
* Fix issue with Unwatched badge not displaying counts if over 99 items exist.

Android TV support is limited to being able to Launch the app and have it appear in the Launcher.  Further support for Android TV will occur once the SDK stablizes.   Sernity DOES run as is, just doesn't use any of
the leanback API.

Known Issues:
* Both Indeterminate and Progress bar are being displayed
* Android KitKat 4.4.4 using touch screen for pausing when playing back causes a force close.
* Shading of the actionbar isn't consistent.


1.7.4-M3 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.7.4-M3.apk

* When playing a video with the internal player, Menu key will bring up/close HUD/OSD.  (Fire TV).
* Android Universal ImageLoader updated to 1.9.2, improves caching and loading of images.


1.7.4-M2 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.7.4-M2.apk

* Redesigned TV Browser detail screen.
* Posters and Banners now have rounded corners.
* Reflection added to the Main Menu screen options.
* Fade In and Fade Out animations added for the On Screen Display for the internal video player.


1.7.4-M1 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.7.4-M1.apk

* Fix issue with downloading multiple images
* Remove tutorial from Main sliding menu.


1.7.3-M2 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.7.3-M2.apk

* Fix several reported force closes around internal media player and illegalstates
* Fix possible Force Close with sliding menu.


1.7.2-M1 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.7.2-M1.apk

* Fix force close issue in Music Browser
* More UI and Image performance enhancements
* Migrate Main Menu creation to use Volley
* Upgrade compatibility library to 19.0.1

1.7.0-M2 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.7.0-M2.apk

* New Overscan setup screen for devices that don't compensate for overscan. (Alon Albert)
* Add version number to About dialog
* Improved watched state while playing videos.
* Various bug fixes and force close fixes
* Migrate Seasons retrieval REST calls to use Volley
* Improve UI responsiveness in Detail view by moving Trailer checking to Handler
* Migrate TV Show retrieval REST calls to use Volley
* Request resized images from Plex, improves display of Grid view on 1st generation Google TV devices
* Configure how FF, REW behave in Settings for internal player.
* French, German and Spanish translations updated.


Thanks again to Alon Albert for the patches and additional features.
1.7.0-M1 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.7.0-M1.apk

* Smart Play TV Shows - In TV Show Browser while selecting a Poster or Banner in grid or detail view, pressing play will play the first unwatched episode in that series. (contributed by Alon Albert)
* New Unwatched Overlay indicator - indicates the number of unwatched shows (contributed by Alon Albert)
* Migrated RESTful calls to Plex to use Android Volley library.
* Performance tweaks for image caching and loading.
* Make use of Square's OkHttp library for network requests.
* Tweaks to updating the watched status on plex (contributed by Alon Albert)
* Time of Day option for internal video player, press T on your remote to toggle display of the Time of day while a video is being played (contributed by Alon Albert)
* Play button can behave like Info button on remotes. Brings up the OSD for the internal video player. (contributed by Alon Albert)

Thanks again to Alon Albert for the patches and additional features.



1.6.1-M1 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.6.1-M1.apk

* Fix some force close issues when browsing Movies that don't have trailers.

Note this version is already in the Play Store and Amazon App stores.


1.6.0-M5 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.6.0-M5.apk

* Add preference setting whether TV Shows previews are searched for on YouTube.  Disabled by default.

If you have used prior versions of 1.6.0, you may want to Clear the apps data to reset the internal SQL database used for caching youtube content.



1.6.0-M4 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.6.0-M4.apk

* Fix Force Close with XLarge screen devices in Grid View and Season Browser.


1.6.0-M3 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.6.0-M3.apk

* Fix Force Close when using Queue and Grid View.
* Add Details context menu when in Grid view for videos.
* Add Subtitle selection to Grid view in Seasons episode selection.
* Add Trailer selection to Grid view in Seasons episode selection.
* Updated How to Contribute readme section.


1.6.0-M2 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.6.0-M2.apk

* Trailer support in Grid View for Movies.
* Cache trailer metadata for faster browsing in subsequent sessions.
* Subtitle Indicator for Grid View.
* Subtitle selection option through context menu in Grid View.

Data is now cached from Youtube when retrieving trailers.  In grid view the first time browsing may
be slowed down but, future sessions should use the cached data and be fast.

1.6.0-M1 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.6.0-M1.apk

* Support for playing back Movie or Episode Trailers/Previews if found on YouTube.

The YouTube Trailer support requires the Official YouTube app be installed.  Trailer support won't be
enabled currently without the official app installed on a device.


1.5.5-M1 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.5.5-M1.apk

* Fix focus issues on devices that don't identify themselves as Android TV devices.
* Provide better support for XLarge displays (i.e. Nexus 10, Kindle Fire HD and HDX)

1.5.4-M1 Available
====
This is a development snapshot of the 1.5.x series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.5.4-M1.apk

* Fix Force Close in MusicActivity
* Support for AllCast for Flinging/Casting videos. Long press a video to cast.

1.5.3-M1 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.5.3-M1.apk

* New preference setting to allow automatic start after device bootup
* Updated to Android-Universal-ImageLoader 1.9.0

1.5.2-M1 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.5.2-M1.apk

* Fix force close for TV Show Poster view
* Remove Ratings nudger for Amazon Apps store compliance.

1.5.1-M1 Available
====
This is a development snapshot of the 1.5.x series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.5.1-M1.apk

* German Language support
* Fix force close when switching views with Genre selected.
* Fix issue where app could force close when video player gets into illegal state.
* Add some logging info for subtitle debugging. Sporadic reports of subtitles not playing with External player.



1.5.0-M4 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.5.0-M4.apk

* Tighter integration with supported players and updating of video progress and watched indicators.
* Fix for category refreshes when switching between the Grid and Details views.  Existing category should stay selected now.
* Updated French and Spanish translations.
* Recently Viewed Shows is now a preferred preference for TV Shows.
* Better support for Plex On Deck functionality.

1.5.0-M3a Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.5.0-M3a.apk

* Fixed Force Close issue on OUYA devices when browsing Music
* More improvements to supported External Players in updating watched status and progress indicators.
* Improvements to progress and watched status for TV Shows and Series.
* Improvements to Internal Player for marking vidoes watched when played all the way to completion.

There are still some minor issues to fix so there will be 1.5.0-M4.



1.5.0-M2a Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.5.0-M2a.apk

* Fixed issue with supported External Player not launching when an episode or video had not been watched.
* Fixed Force Close on Nexus 7 when returning from watching a video in Season view.
* Fixed issue with Progress overlays not always being updated correctly for TV Shows, Seasons, and Episodes.

1.5.0-M2 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.5.0-M2.apk

* Improved integration with MX Player/Pro and ViMu players.  Now will prompt for Resume if necessary.  If you choose Restart it will start from the beginning if you choose to Resume it'll pass the resume offset position. 
* Fixed issue with On Deck in the TV Shows not updating the playback position if using an external player.   Playback position will now be updated, if a show is watched at least 91% it will be marked as Watched.   Screen should refresh after playback finishes and the next episode should be available to be selected. 
* TV Shows now have their own preference option to select the Preferred Starting Category filter.   Movies and TV Shows no longer share the same preference.  Existing preference only affects movies, you will need to select one for TV shows if you want something other than the default All. 
* Details view for Movies and Episodes now shows the Duration of the Movie or Episode in the infographic bar. 

A note about the MX Player support.   By default MX Player will try to handle Resuming itself.  It is recommended to disable this functionality in MX Player by going to it's settings then Tools->Player->Resume Watch and changing the value to No.   If this is not done, then you may be prompted twice for the Resume if you selected to Restart from the beginning.    ViMu doesn't have this issue.    

System Default players will never get the Resume prompt as we have no way of knowing if they can do a resume and return the necessary information back to Serenity to update Plex. 

1.5.0-M1 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.5.0-M1.apk

Features and Improvements:
* Improved integration with supported External Players.
* New External Player selection preference setting.
* Update Watched indicators when returning from internal and external players
* Code clean up and refactorings


1.4.6-M1 Available
====
This is a development snapshot of the 1.4.x series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.4.6-M1.apk

Features and Improvements:
* Includes all focus related fixes from 1.4.5
* Fix force close when returning from Season browser to TV Show browser.  Menu was getting into an illegalstate.


1.4.4-M2 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.4.4-M2.apk

Features and Improvements:
* Add All episodes in a season or a series through Seasons view to Video Queue
* Add TV Show Title to TV Show Grid view browser
* Increase number of viewable seasons on Season view.
* Add Overscan preference setting.  Enable if screen elements are being cutoff due to TV overscan.
* Enable context menu keys and remote buttons on Seasons view.
* Improved focus when entering Seasons view for the first time.


1.4.4-M1 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.4.4-M1.apk

Features and Improvements:
* TV Show Grid view
* TV Episode Grid View for Season view
* Sliding menu for TV Show and Seasons
* Play all Videos from Queue option for TV Show and Seasons menu (need to add videos to queue)
* Fix issue for Movie Grid View and in progress videos not playing.

1.4.3-M2 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.4.3-M2.apk

Features and Improvements:
* Improved Overlays indicators for Watched, Inprogress, and Unwatched
* Preference setting for how Menu key behaves. By default enables sliding menu, turn off for Context menu
* Google TV can use RED button for context menu.



1.4.3-M1 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.4.3-M1.apk

Features and Improvements:

* Improved foreign language subtitle support. Should handle all character encodings from Opensubtitles.org
* Watched indicator overlay icon on posters in all views.

1.4.2-M2 Available
====
This is a development snapshot of the 1.4.x series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.4.2-M2.apk

Features and Improvements:

* Improved layouts for OUYA to compensate for Overscan
* Improved D-PAD focus support


1.4.2-M1 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.4.2-M1.apk

Features and Improvements:
* Better D-Pad support for Android based TV sticks and boxes.
* OUYA game controller support!
 * L1, R1 - Rewind/Fast Forward in video play back, Page Back/Page Forward in browser modes.
 * Y button - Info when playing video with internal player, Context menu when browsing.
 * O - Pause when playing a video
 * Ouya Menu - brings open the sliding side menu when available.
* Layout tweaks for Android 4.3 devices
* Google TV remote support for playing videos from tablet on Google TV
* Play on TV renamed "Cast/Fling with"
* Fix reported Null Pointer Crash when browsing gallery.


1.4.1-M1 Available
====
This is a development snapshot of the 1.4.x series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.4.1-M1.apk

Features and Improvements:

* Fix issue on non-Google TV devices where external player setting was not being remembered.
* Video Queue now works with MX Player, must have MX Player 1.7.19
* Cleaner detail view for Movies and Episodes


1.4.0-RC4 Available
====
This is a development snapshot of the 1.4.x series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.4.0-RC4.apk

Features and Improvements:
* Fix issue for Logitech Revue and 1st generation Sony Google TVs not displaying some main menu background images. (Thanks to Thomas and Denys for reporting and testing)
* Make sure focus is going to Gallery's first instead of menu icon.
* Make it clearer when the Gallery has focus.  Blue box focus, gray box selected but not focused.
* Removed Change Log...will add it back during a maintenance release.


1.4.0-M3 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.4.0-M3.apk

Features and Improvements:
* Continuous Play support for External Players
* Preference to enable or disable queue support for external players
* Pressing Back exits video queue playback.  Continuous play happens once the current video reaches the end.
* Playing videos from the Queue always starts at the beginning of each video.
* Play All has moved to the Side Menu
* Added side menu to Episode browser.
* Improved D-Pad navigation with Sliding Menu
* Change Log dialog for when a new version is installed.
* Reminder prompt to rate the app in the play store.  (Note this is a one time prompt, 14 days after initial installation of the app).
* Force ViMu to start playback from Plex's offset position.

1.4.0-M2 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.4.0-M2.apk

Features and Improvements:
* Implement Video Queue and Continuous Playback from queued videos
* Fix issue with Subtitle dialog not displaying for TV Episodes if subtitles are available
* Seek videos by percentage with keyboard. 1 = 10%, 2 = 20%, 3 = 30%,.... 0 = restart
* Clean up Infographic icons for better clarity
* Add "Clear Video Queue" option to main side menu on the first screen.
* Long press a video and select "Add Video to Queue" to add it to the playback queue.
* Long press any video and select "Play All Videos from Queue" to play back any videos in the queue.

This is a first cut at Queueing videos for playback and continuous play.  So it is bound to have some
bugs and usability issues.  One known issue is that if you have queued videos and press the Back button it will start the next video not take you back to the prior activity screen.  Will look into a prompt that will allow you to completely get out of the video queue playback.

Videos are queued using a FIFO (First in First out method).  Once a video is started playing it is removed immediately from the queue.  If you need to clear the queue, just go the main menu, select options or hit the menu button on the remote, and select Clear Video Queue from the sliding menu.

Single videos can still be played, just make sure your Video Queue is empty.  More enhancements and refinement to come in 1.4.0-M3. Please provide feedback and suggestions for improvement.





1.4.0-M1 Available
====
Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.4.0-M1.apk

Features and Improvements:
* Implement sliding menu drawer
 * Toggle menu drawer with Menu key on remote
 * Navigate to menu drawer icon with D-Pad and select it.
 * Press Back to close the drawer
 * Slide menu drawer out from the left (works on touch enabled devices)
 * Peek at menu drawer contents (works on touch enabled devices)
 
This implements functionality similar to the Google TV LeftNavBar, but keeps the menu hidden until it is requested.  The only screens that have the functionality right now are the MainMenu and the Movie Browser.

**MainMenu** - menu drawer provides options for clearing the image cache, and a link to the early tutorial on using sernity.

**Movie Browser** - menu drawer provides options currently for switching between Grid View and Details View.   The preference is remembered so the next time you come back into that screen you will get the last view displayed.


1.3.7-M1 Available
====
This is a development snapshot of the 1.3.0 series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.3.7-M1.apk

Features and Improvements:
* Fix possible Force Close when no servers are detected by GDM.
* Fix flashing of animations where they would play twice.
* Only Fade In episode background the first time or when background changes.


1.3.6-M2 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.3.6-M2.apk

Features and Improvements:
* Additional tweaks to see if "Good Day Mate" server discovery can occur more reliably.  Bind to group 239.0.0.250 for the communication as Plex Home Theater does.


1.3.6-M1 Available
====
This is a development snapshot of the 1.3.0 series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.3.6-M1.apk

Features and Improvements:
* Support Plex's "Good Day Mate" server discovery protocol.
* Auto Configure serenity to use a discovered server if it has not already been set.
* Remove Cling DNLA library.


1.3.5-M2 Available
====

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.3.5-M2.apk

Features and Improvements:
* Improved French translations (thanks to Moscard).
* Adjust transparency level for unselected items.
* Fix issue with Season not being displayed in some instances when browsing episodes.
* Fix space issue with Episode in french translation.
* Add option to enable or disable animation scrolling in the Gallery views.


1.3.5-M1 Available
====
This is a development snapshot of the 1.3.0 series.  If you want to test this version and have previously purchased Serenity from the Google Play Store, you will need to uninstall that version and install this version as the certificates that the app is signed with is not compatible.  When the app is released to the play store it will be signed with the release certificate and automatic updates will work.

Download: http://nineworlds.github.com/serenity-android/downloads/Serenity-1.3.5-M1.apk

Features and Improvements:
* Localization support for French and Spanish languages.  This only handles items the app itself provides items from Plex are not localized as that is the responsibility of the plex server, make sure you have it's settings set correctly to provide you localized descriptions.
* Add Holo skin to Video and Music player Seeker Bar
* Allow D-Pad/Remote wrap around navigation in Movie and Episode gallery browser.  
* Support for Plex meta data regarding Season and Episode number (finally found the info).
* Indicate when a Movie or Episode has been partially watched.
 * Unwatched  no views or progress at zero
 * Partial Watched progress greater than zero but less than 90% of the complete duration.
 * Watched progress greater than 90% of the duration of the movie or episode.
* Tweak the Menu on the main screen.  Fixes mis-aligned text and polishes the look up a bit.



1.3.3-M2 Available
====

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

<a title="web analytics" href="http://statcounter.com/"
target="_blank"><img
src="http://c.statcounter.com/8703312/0/f6eb1cb3/1/"
alt="web analytics" style="border:none;"></a>