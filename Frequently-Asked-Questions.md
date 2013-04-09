MyPlex Support
----
See our [[MyPlex]] support page for getting Serenity and MyPlex configurations to play nicely.

Keyboard and Remote Controls
=====

1. What are the available Keyboard/Remote Controls for Serenity.

There are several, and they can be found on the [[Remote-and-Keyboard-Controls]] page.

Subtitles
====

**1. Some subtitles are missing for tv shows or movies.**

There are times when the Plex Media Server can take as much as 20 seconds to return the complete metadata for a video.  If this happens it will delay the showing of the Subtitle selection box.  If this happens to you please report the issue along with Plex Media Server log files (you plex media server should be in debug mode), to our project web site so we can forward the logs onto the Plex developers.   This is not an issue with Serenity but with the backend server, and the developer's need the files.  The underlying issue is that Plex checks the last time the metadata was requested when accessing detailed information about a show or movie. If it thinks it needs to run a metadata scan on the data to obtain the latest information, it will run the Plex media scanners.  Unfortunately this can take up to 20 seconds at times for this to run and data requested for subtitle streams to be returned.   If the scanner doesn't need to run you should see the data immediately.   This has been reported to the Plex deverlopers, but as of this writing there is no update on if this will be addressed.

If your Plex Media Server has been running a long time between reboots, you can try restarting your Plex Media Server service.  This in many cases seems to fix the issue with the subtitle retrieval times.

**2. The language for the subtitle is displaying as Unknown in the drop down box.**

Make sure you have followed the naming rules from the [Plex Nine Subtitles] support page.  There is a very specific format that needs to occur for the language of the subtitle to be picked up.

**3. What subtitle formats are supported.**

Currently only SubRip fortmats are supported.  If you have a SubRip (SRT) formatted subtitle and it is not displaying in the internal player, we need a copy of that file for testing purposes. Please click the Issues link above and create a new issue. Info should contain where the subtitle can be found that is causing the problem.

**4. There are three entries in the drop down list box but I only have one srt with the movie.**

This is a Plex Media Server metadata issue.  At one time you had another subtitle under a different name. Then either deleted one of the subtitles that didn't have a language code, or added a new one that does have a language code.  The only way we have found to fix this, is to remove the movie and subtitle, run a rescan, and then add them back to the plex, and rescan again.  Please report this issue to Plex so they can fix it on the server side.

**5. I have an MKV/MP4 with embedded subtitle tracks, but they aren't displaying. How can I get them to playback.**

Serenity only supports the use of SRT external subtitles.  However, you can extract the subtitles from MKV and MP4 containers to an external SRT file.  Once they are extracted, and the files named to follow the Plex Media Server naming conventions, plex will detect them and play them back.  See [How to extract subtitles](http://superuser.com/questions/393762/how-to-extract-subtitles-from-mp4-and-mkv-movies) for more information.

Another option for Google TV is to use the external player [ViMu](https://play.google.com/store/apps/details?id=net.gtvbox.videoplayer), which has some limited support for subtitles embedded in MKVs.  See their [docs](http://www.vimuplayer.com/docs/) for more information on how to enable subtitles from MKVs.

Last option is to encode your videos using Handbrake so that subtitles are burned into the video.   This is useful for situations in which subtitles need to be forced at certain points in the movie, but are not needed through out.