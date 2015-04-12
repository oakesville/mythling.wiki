Build Mythling from GitHub-hosted source, and run this local build on your device.

###Contents
[Installation](#user-content-installation)<br/>
[External Players](#user-content-external_players)<br/>  

<a name="installation"/>
###Installation
Until Mythling has been fully tested and submitted as a Fire TV app, it won't be available
through the regular Amazon.com site.  In the meantime, here are the three options for installing
Mythling on Fire TV.

####1. Live App Testing
This is the preferred option as it uses Amazon's real-world production distribution mechanism.
It requires that you enroll in the Live App Testing group for Mythling.
  - To enroll in Live App Testing:  
    - Anyone interested can sign-up for Live App Testing by simply posting a message to the mythling-users
      group asking to be enrolled:  
      https://groups.google.com/forum/?hl=en#!forum/mythling-users  
    - Note: Unfortunately to receive a Live App Testing invite you must opt in to Amazon Marketplace Communications.
      To do this, log on to Amazon and go to My Account and click on E-Mail Preferences and Notifications under Settings.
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
    - From the Fire TV home screen, select Settings.
    - Go to System > Developer Options.
    - Enable both ADB Debugging and Apps From Unknown Sources.
    - Go to System > About > Network, and note your Fire TV's IP address.
  - Install through ADB:
    - Install the Android SDK:  
      https://developer.android.com/sdk/index.html
    - Follow Amazon's instructions for connecting through ADB:  
      https://developer.amazon.com/appsandservices/solutions/devices/fire-tv/docs/connecting-adb
    - Follow these instructions under Installing Your App (Command Line):  
      https://developer.amazon.com/appsandservices/solutions/devices/fire-tv/docs/installing-and-running-your-app#Installing%20Your%20App%20%28Command%20Line%29
  - Run Mythling on Fire TV:
    - From the main screen, select Settings > Applications, and find Mythling.
    - Select Launch Application.
    - Have fun!  Feedback through [mythling-users](https://groups.google.com/forum/?hl=en#!forum/mythling-users) is appreciated.

####3. Developer Setup
Use this method if you'd like to debug Mytling on Fire TV.
  - Setup your development environment and follow the steps under Running on Fire TV:   
    - [[Developer Setup]]

<a name="external_players"/>
###External Players
1. [VLC](http://www.videolan.org/vlc/index.html)
     
2. [Kodi](http://kodi.tv/)
