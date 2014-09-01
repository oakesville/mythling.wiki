Mythling comes with a PHP-implemented services API that's optimized for
retrieving structured media lists.  This API adds capabilities currently lacking
in the [MythTV Services API](http://www.mythtv.org/wiki/Services_API), like Music
listings and a Search function.  Retrieving media lists is faster in Mythling
when it uses these specialized services, because the results come pre-organized in
the way the app uses them, and all sorting/filtering takes place on the server (actually 
in the database).  Mythling services overlap only a fraction of MythTV services, and
are not a substitute by any means.  For example, Mythling services do not preform the
heavy lifting involved in actually transcoding and streaming content.

####Contents
[Setup](#user-content-setup)<br/>
[Video Categorization](#user-content-video_categorization)<br/>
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
     http://<backend_ip>/mythling/media.php?type=recordings

3. External Access
   - For access from the Internet, configure Apache HTTP Proxying as described in [[External Network Access]].

<a name="video_categorization"/>
###Video Categorization
It goes without saying that security is paramount when exposing media

<a name="limitations">
###Limitations
