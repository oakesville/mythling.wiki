Install and run Mythling on Fire TV.

###Contents
[Installation](#user-content-installation)<br/>
[External Video Players](#user-content-external_video_players)<br/>  

<a name="installation"/>
###Installation
Until Mythling has been fully tested and submitted as a Fire TV app, it won't be available
through the regular Amazon.com site.  In the meantime, here are three options for installing
Mythling on Fire TV.

####1. Live App Testing
This is the preferred option as it uses Amazon's real-world production distribution mechanism.
It requires that you enroll in the Live App Testing group for Mythling.
  - To enroll in Live App Testing:  
    - Anyone interested can sign-up for Live App Testing by simply posting a message to the mythling-users
      group asking to be enrolled:  
      https://groups.google.com/forum/?hl=en#!forum/mythling-users  
    - Note: Unfortunately to receive a Live App Testing invite you must opt in to Amazon Marketplace Communications.
      To do this, log on to Amazon and go to My Account and click on E-Mail Preferences and Notifications under Message Center.
  - Once you've received the invitation:
    - Click on the link to the Amazon website for your locale.
    - On Amazon click "Get now with 1-Click".  
    - Then in Fire TV go to Settings > My Account, and select "Sync Amazon Content".  
    - Then go to Apps Library to download and install Mythling.
    - Have fun!  Feedback through [mythling-users](https://groups.google.com/forum/?hl=en#!forum/mythling-users) is appreciated.

####2. Sideload
Sideloading is more complicated because it requires you to download and install the Android SDK.
  - Download the APK from GitHub:
    - https://github.com/oakesville/mythling/raw/rel-1.2/mythling.apk
  - Enable APK Installation in Fire TV:
    - From the Fire TV main screen, select Settings.
    - Go to System > Developer Options.
    - Enable both ADB Debugging and Apps From Unknown Sources.
    - Go to System > About > Network, and note your Fire TV's IP address.
  - Install through ADB:
    - Install the Android SDK:  
      https://developer.android.com/sdk/installing/index.html
    - Follow Amazon's instructions for connecting through ADB:  
      https://developer.amazon.com/appsandservices/solutions/devices/fire-tv/docs/connecting-adb
    - Follow these instructions under Installing Your App (Command Line):  
      https://developer.amazon.com/appsandservices/solutions/devices/fire-tv/docs/installing-and-running-your-app#Installing%20Your%20App%20%28Command%20Line%29
  - Run Mythling on Fire TV:
    - From the main screen, select Settings > Applications > Manage Installed Applications.
    - Find Mythling and select Launch Application.
    - Have fun!  Feedback through [mythling-users](https://groups.google.com/forum/?hl=en#!forum/mythling-users) is appreciated.

####3. Developer Setup
Use this method if you'd like to debug Mythling on Fire TV.
  - Setup your development environment and follow the steps under Running on Fire TV:   
    - [[Developer Setup]]

<a name="external_video_players"/>
###External Video Players
Mythling's built-in video playback uses the standard Fire TV media player, which does not support streaming raw MPEG-2 content.
This means you're forced to choose the "Transcode to HLS" option on the playback dialog for MPEG-2 files.  It's nice to avoid
transcoding if possible for the following reasons:
  - Transcoding consumes CPU and disk resources on your MythTV backend server.
  - Just-in-time transcoding can cause playback lags, especially with underpowered backends.
  - HLS streams cannot be seeked or bookmarked in the default media player.

GitHub [Issue #41](https://github.com/oakesville/mythling/issues/41) proposes adding built-in MPEG-2 decoding ability to Mythling.
In the meantime for MPEG-2 content you may want to consider using an external video player.  The external players listed below provide 
hardware-based MPEG-2 decoding on Fire TV, so they support direct streaming of raw files.  To enable external players
in Mythling go to Network/Playback settings and under Video Player switch from Built-In to External App.
  - **Note:** While MPEG-2 playback works fine on a regular Fire TV box, users have reported performance issues on Fire TV Stick.

####[VLC](http://www.videolan.org/vlc/index.html)
VLC is an open source player with excellent codec support and is easy to install since it's available in the Amazon store.
The only drawback to VLC is that it currently doesn't support bookmarks and seeking/fast-forward is problematic.
  - Install VLC from the Amazon Store:
    - From the Fire TV main screen select Search.
    - Using text or voice search find and install VLC.
     
####[Kodi](http://kodi.tv/)
Kodi is a very powerful open-source media center that comes with a slick but complicated user interface.  It's not available
through the Amazon store, so its APK must be installed through sideloading.  Kodi does support bookmarks, and seeking is pretty solid.
Annoyances with Kodi include nonstandard back button handling button so that quitting playback requires five button presses.  Also,
Kodi's APK is very large (about 4 times the size of VLC's), so it takes up a lot of real estate.
  - Download the Kodi APK for Android ARM CPUs:
    - http://kodi.tv/download/
  - Install Kodi through Sideloading:
    - http://kodi.wiki/view/HOW-TO:Install_Kodi_on_Fire_TV
    