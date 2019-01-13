### Spotify

Spotify's API Search endpoint returns 4 possible object types: album, artist, track and playlist.  The type keyword in the query determines which of the four types will be returned.  In our case, we will be usingthe track object type.

* How does Spotify work when creating a playlist?  These would be relevant if allowing other object types.
  * Can you add an album to a playlist?  If you can, does this mean Spotify adds all of the songs on that album behind the scenes to the playlist?  Or do we need to then search for all of the tracks on the album ourselves and then add them to the playlist.
  * Can you add an artist to a playlist?  If you can, does this mean Spotify adds all of the songs in songs that artist's library behind the scenes to the playlist?  Or do we need to then search for all of the tracks by that artist ourselves and then add them to the playlist.
  * Regarding the object order:  track is a member of album, album is a member of artist.  If I add a track to a playlist and later add the album that track is from to the playlist, is that track now in my playlist twice, or does Spotify know to remove duplicates.  Same question for either track or album when an artist is added to a playlist.
  * If I reverse the previous actions (i.e. add track => add artist (remove duplicate song) => delete artist), is the original add track action put back in?  Or is it still deleted?

* Search results are wrapped in a paging object.

* All objects have a key named 'type'.

Which activities require access to the Spotify API and which authorization flows are needed:
1. Search for tracks, album tracks and artist tracks.
   <p>sample request:</p>

   ```https://api.spotify.com/v1/search?q=tania%20bowra&type=artist -H Authorization: Bearer {your access token}```

2. Save playlist to user account.