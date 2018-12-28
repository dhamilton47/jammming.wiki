Spotify Search endpoint returns 4 possible object types, based on the object types allowed in the query.  In our case, case we will be allowing album, artist and track object types.  Since we ultimately need tracks, we need to find a way to convert artist and album into tracks.

Return results are wrapped in a paging object.

All objects have a key named 'type'.

Which activities require access to the Spotify API and which authorization flows are needed:
1. Search for tracks, album tracks and artist tracks.
   <p>sample request:</p>

   ```https://api.spotify.com/v1/search?q=tania%20bowra&type=artist -H Authorization: Bearer {your access token}```

2. Save playlist to user account.