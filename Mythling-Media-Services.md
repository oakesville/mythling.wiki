Mythling comes with a set of PHP-implemented services that are optimized for
retrieving structured media lists.  These add capabilities currently lacking
in the [MythTV Services API](http://www.mythtv.org/wiki/Services_API), like Music
listings and a Search function.  Retrieving media lists is faster in Mythling
when it uses these specialized services, because the results come pre-organized in
the way the app uses them, and all sorting/filtering takes place on the server (actually 
in the database).  Mythling services overlap only a fraction of MythTV services, and
are not a substitute by any means.  For example, Mythling services do not perform the
heavy lifting involved in actually transcoding and streaming content.

####Contents
[Setup](#user-content-setup)<br/>
[Supported Parameters](#user-content-supported_parameters)<br/>
[Video Categorization](#user-content-video_categorization)<br/>
[Storage Groups](#user-content-storage_groups)<br/> 
[Limitations](#user-content-limitations)<br/>

<a name="setup"/>
###Setup
1. Install Apache with PHP according to the instructions for your distribution.
   - Beyond the basics, the required packages include php-mysqlnd.
   - If you've installed [MythWeb](http://www.mythtv.org/wiki/MythWeb), you already have everything you need.

2. Install Mythling Services
   - Download media.php from GitHub:   
     https://github.com/oakesville/mythling/blob/master/media.php
   - If necessary, edit the first four lines to reflect your MythTV database information. 
   - Copy media.php somewhere under your Apache document root.  The suggested location is mythling/media.php.
   - Test service access from a browser:   
     http://&lt;backend_ip>/mythling/media.php?type=recordings

3. Open External Access
   - For access from the Internet, configure Apache HTTP Proxying as described in [[External Network Access]].
   
4. Configure On Device
   - In the Mythling Connections preferences, enable the Backend Web Server and slide the Media 
     Services switch to Mythling.  In the Credentials section set the Backend Web user and password.
   - Navigate back to the main screen and it'll use Mythling services to populate the list. 

<a name="supported_parameters"/>
###Supported Parameters
better understand how svcs are used,
type param: recordings,liveTv,videos,movies,tvSeries,music

<a name="video_categorization"/>
###Video Categorization
metadata or directories (prefs explanation)
videos metadata categorization (both Mythling and MythTV services): season/ep=tv, inetref & !seas/ep=movie
base urls prefs 

<a name="storage_groups"/>
###Storage Groups
Mythling services work with or without Video Storage groups.

<a name="limitations">
###Limitations
 - Mythling services work with or without the Videos storage group.
   However, currently only a single storage group directory is supported:<br/>
   https://github.com/oakesville/mythling/issues/8
