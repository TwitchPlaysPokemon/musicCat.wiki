Scope: Wrapper for Winamp and Music library. Necessary info passed to musiccat on initializing (library path, etc)

* on init, call refresh function to combine metadata in recursive music library folders into a big metadata (library path passed via argument), make a dict and pass that to tpp (refresh_song_list)
* play a specific song
* play a random song (from a category)
* search for a song or game and return metadata dict
* set winamp's volume
* optionally, pause winamp and play winamp functions

Musiccat should not touch the DB. Everything else in the program only knows about songids; only musiccat should know the BRSTM path/category