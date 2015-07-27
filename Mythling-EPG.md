A streamlined, mobile-first program guide for MythTV.

###Contents
[Installation](#user-content-installation)<br/>
[Customization](#user-content-customization)<br/>

<a name="installation"/>
###Installation
Mythling EPG comes embedded in the [Mythling](http://oakesville.github.io/mythling/) Android app.  If you've installed Mythling 
according to the [Setup Guide](Home), the fully-functional EPG is available through the action menu.
However, Mythling EPG is 100% HTML5 and can also run on its own in any browser.  You may choose to host Mythling EPG outside of the app
so that you can access it from your desktop PC or iOS device.  Or you may want to customize the source.  Either way, if you decide to host
outside of Mythling, you can configure the Android app to also use your hosted EPG.

####Instructions for hosting outside of Mythling:
  - You need MythTV 0.27 or later. The easiest way to host Mythling EPG is to use MythTV's built-in web server.
  - Download the [distribution zip file](http://oakesville.github.io/mythling/epg/) and unpack the distribution zip file into the 
    root directory of your backend's built-in web server.  On Fedora Linux the root directory is as follows:
    - /usr/share/mythtv/html (for pre-packaged MythTV installations)
    - /usr/local/share/mythtv/html (for built-from-source MythTV)
  - Point your browser to: http://<backend-ip>:6544/mythling-epg/guide.html (or guide-omb.html for older browsers).
  
<a name="customization"/>
###Customization
There are a number of user options that Mythling EPG supports.  These can be passed as standard URL parameters from the browser, or in the Mythling
app they can be set through the Program Guide settings screen.  The mythling-epg stylesheet can also be customized.
  
####Parameters
  - startTime - The ISO-formatted start time for MythTV guide data.  Defaults to the present client time.
    - ```startTime=2015-07-12T06:00:00.000Z```
  - two - this is two
  
####Stylesheet
  - mythling.css  
  - icons
  - header height
