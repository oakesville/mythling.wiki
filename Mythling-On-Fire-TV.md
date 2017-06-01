Install and run Mythling on Fire TV.

### Contents
[Installation](#user-content-installation)<br/>
[MythTV Connection](#user-content-mythtv-connection)<br/>
[Remote Buttons](#user-content-remote-buttons)<br/>
[Video Playback Options](#user-content-external_video_players)<br/>  

<a name="installation"></a>
### Installation Options

#### 1. From Amazon
The easiest way.  Preferred for most folks.
  - In your browser:  
    - Go to amazon.com and search for Mythling.
    - Click "Get now with 1-Click" (it's free).
  - On your Fire TV:
    - Go to Settings > My Account, and select "Sync Amazon Content".  
    - Then go to Apps Library to download and install Mythling.

#### 2. Live App Testing
This gives you access to the beta version of Mythling.
It requires that you enroll in Amazon's Live App Testing group for the app.
  - To enroll in Live App Testing:  
    - Anyone interested can sign-up for Live App Testing by simply posting a message to the mythling-users
      group asking to be enrolled:  
      https://groups.google.com/forum/?hl=en#!forum/mythling-users  
    - Note: Unfortunately to receive a Live App Testing invite you must opt-in to marketing emails from Amazon.
      To do this, log on to Amazon and go to My Account and click on E-Mail Preferences and Notifications under Message Center.
      From there, expand Promotional Emails under Email Preferences and enable Amazon Appstore emails.
  - Once you've received the invitation:
    - Click on the link to the Amazon website for your locale.
    - On Amazon click "Get now with 1-Click".  
    - Then in Fire TV go to Settings > My Account, and select "Sync Amazon Content".  
    - Then go to Apps Library to download and install Mythling.
    - Feedback through [mythling-users](https://groups.google.com/forum/?hl=en#!forum/mythling-users) is appreciated.

#### 3. Sideload
Sideloading is more complicated because it requires you to download and install the Android SDK.  Also, you must go through "Manage Installed Applications" to launch Mythling.
  - Download the APK from GitHub:
    - https://github.com/oakesville/mythling/raw/master/raw/rel-2.1/mythling-release.apk
  - Enable APK Installation in Fire TV:
    - From the Fire TV main screen, select Settings.
    - Go to System > Developer Options.
    - Enable both ADB Debugging and Apps From Unknown Sources.
    - Go to System > About > Network, and note your Fire TV's IP address.
  - Install through ADB:
    - Install the Android SDK:  
      https://developer.android.com/sdk/installing/index.html
    - Follow Amazon's instructions for connecting through ADB:  
      https://developer.amazon.com/public/solutions/devices/fire-tv/docs/connecting-adb-to-fire-tv-device
    - Follow these instructions under Installing Your App (Command Line):  
      https://developer.amazon.com/appsandservices/solutions/devices/fire-tv/docs/installing-and-running-your-app#Installing%20Your%20App%20%28Command%20Line%29
  - Run Mythling on Fire TV:
    - From the main screen, select Settings > Applications > Manage Installed Applications.
    - Find Mythling and select Launch Application.
    - Have fun!  Feedback through [mythling-users](https://groups.google.com/forum/?hl=en#!forum/mythling-users) is appreciated.

#### 4. Developer Setup
Use this method if you'd like to debug Mythling on Fire TV.
  - Setup your development environment and follow the steps under Running on Fire TV:   
    - [[Developer Setup]]

<a name="user-content-mythtv-connection"></a>
### MythTV Connection
For Fire TV Mythling presents a simplified setup interface.  Under the Connect settings category there's a single text box for
entering backend host information.  Typically this involves entering just the IP address of your MythTV backend server.  However, if you're
not using the default port (6544) you'll need to enter a value in the form: `<backend_ip>:<backend_port>`.  And if your Myth Services setup
requires Digest Authentication, you need to include your login credentials information as follows: `<user>:<password>@<backend_ip>:<backend_port>`.

<a name="user-content-remote-buttons"></a>
### Remote Buttons
| Button             | Action                |
| ------------------ | --------------------- |
| Play/Pause         | Play or pause video   |
| Rewind             | Ratchet rewind speed  |
| Fast-Forward       | Ratchet ff speed      |
| Left               | Skip back 10 seconds  |
| Right              | Skip ahead 30 seconds |
| Up                 | Skip back 10 minutes  |
| Down               | Skip ahead 10 minutes |
| Center-Up-Up       | Toggle Auto-Skip      |
| Center-Down-Down   | Next Audio Track      |

<a name="external_video_players"></a>
### Video Playback Options
Mythling's built-in video playback can be set to use LibVLC or the standard Fire TV media player.
By default mpg and ts files are streamed raw, and the built-in LibVLC video player is used.
To override these defaults (for example: to transcode to HLS, or to use an external app for playback),
check the "Always Prompt for Playback Options" box under Basic Setup preferences.

  - **Note:** While MPEG-2 playback works fine on a regular Fire TV box, users have reported performance issues on Fire TV Stick.

In Mythling 2.0 one of the built-in players is usually the best option since they generally support seeking,
skipping and saving current position on exit.  However, you can also use an external player, and a couple of these
are described below.

#### [VLC](http://www.videolan.org/vlc/index.html)
VLC is an open source player with excellent codec support and is easy to install since it's available in the Amazon store.
The main drawback to VLC is that it currently doesn't support bookmarks and seeking/fast-forward is problematic.
  - Install VLC from the Amazon Store:
    - From the Fire TV main screen select Search.
    - Using text or voice search find and install VLC.
     
#### [Kodi](http://kodi.tv/)
Kodi is a very powerful open-source media center that comes with a slick but complicated user interface.  It's not available
through the Amazon store, so its APK must be installed through sideloading.  Kodi does support bookmarks, and seeking is pretty solid.
Annoyances with Kodi include nonstandard back button handling button so that quitting playback requires five button presses.  Also,
Kodi's APK is very large (about 4 times the size of VLC's), so it takes up a lot of real estate.
  - Download the Kodi APK for Android ARM CPUs:
    - http://kodi.tv/download/
  - Install Kodi through Sideloading:
    - http://kodi.wiki/view/HOW-TO:Install_Kodi_on_Fire_TV
    