####Contents
[Videos Storage Group](#user-content-videos_storage_group)<br/>
[Artwork Storage Groups](#user-content-artwork_storage_groups)<br/>
[Limitations](#user-content-limitations)<br/>

<a name="videos_storage_group"/>
###Videos Storage Group
Mythling works with our without [MythVideo Storage Groups](http://www.mythtv.org/wiki/MythVideo#Storage_Groups).
However, if you're using the MythTV Services API for media lists instead of [[Mythling Media Services]],
you'll need to compile MythTV fixes/0.27 from source and include the following GitHub pull request:<br/>
https://github.com/MythTV/mythtv/pull/84

Currently Mythling services can only support a single directory for the Videos storage group
(see [Limitations](#user-content-limitations)).

<a name="artwork_storage_groups">
###Artwork Storage Groups
For displaying artwork in Mythling Detail Mode, it's required that you set up artwork storage groups.
These can include any of the following:
 - Coverart
 - Fanart
 - Banners
 - Screenshots
On the Mythling Artwork preference screen you can select which storage group contains
the desired artwork for each media type.

<a name="limitations">
###Limitations
 - If MythVideo is set up using the Videos storage group, currently in Mythling services 
   only a single storage group directory is supported.  This will be rectified in Release 1.1:<br/>
   https://github.com/oakesville/mythling/issues/8
