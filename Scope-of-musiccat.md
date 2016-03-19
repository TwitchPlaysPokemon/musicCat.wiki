Scope: Wrapper for Winamp and Music library. Necessary info passed to musiccat on initializing (library path, winamp playlist storage directory (default to tempfile made directory), etc)

* on init, combine metadata in recursive music library folders into a big metadata (library path passed via argument), store as named tuples on MusicCat object (song_id -> song_tuple)
* play a specific song
* search for songs matching arbitrary string query
* get metadata of specific song
* set volume
* pause
* resume
* command-line access to all of the above functionality (also command to print the number of songs)

No database access.

No file access other than metadata reading, winamp playlist generation and checking that each song file exists.