###Videos Storage Group
Mythling works with our without the [Videos storage group](http://www.mythtv.org/wiki/MythVideo#Storage_Groups).
However, if you're using the MythTV Services API for media lists instead of [[Mythling Media Services]],
you'll need to compile MythTV from sources and include the following GitHub pull request:<br/>
https://github.com/MythTV/mythtv/pull/84

Currently Mythling services can only support a single directory for the Videos storage group
(see [Limitations](Mythling-Media-Services#user-content-limitations)).

###Artwork Storage Groups
Artwork in Mythling detail mode requires supporting storage groups (eg Coverart)
