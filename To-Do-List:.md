things musicCat must do (fulfilled in preferred order):

* (X) use a selector to determine the next song from a category, as well as providing an easy way to implement a new selector
* (X) do a sort of auto-correct for typo'd song IDs when a user requests a song or such (fuzzy matching)
* (X) call and use Winamp to play all songs [parsing the metadata]
* ( ) edit change or update song's specific volume
* ( ) able to assign a gameID a song volume across the board
* ( ) edit change or update ratings for songs
* ( ) change a specific song's cooldown period by assigning a slowed or throttled tag (18 hours or 30 hours instead of 6 hours)
* ( ) Have a config file for changing the following: path to metadata, default volume for winamp, whether the debug menu is being used
* ( ) comply with PEP 8 standards ( https://www.python.org/dev/peps/pep-0008/ ).

by default, there should be these selectors

* random song from a category selector
* random by rating weight
* play a specific song by songID
* play a specific hardcoded song
* play a specific game's songs by category, raise an exception and default to random song by category if no song in that category exists