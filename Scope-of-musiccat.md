Scope: Wrapper for Winamp and Music library. Necessary info passed to musiccat on initializing (library path, etc)

* on init, call refresh function to combine metadata in recursive music library folders into a big metadata (library path passed via argument), make a dict and pass that to tpp (refresh_song_list)
* play a specific song
* play a random song (from a category)
* search for a song or game 
* set winamp's volume