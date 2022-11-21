# Import Spotify Playlists
Some users have used Spotify over a decade now. Maybe you have some songs in your local music repository that are also included in some of your Spotify playlists. To copy the playlist into Soundcore, the feature of importing playlists was developed for. 

## Creating a new import
To start importing a playlist, you have to go to the admin section of the application. There, you navigate to `Import`. \
Click on `New Import`. In the dialog window you have to provide a url to a spotify playlist. This url can be obtained by clicking on share in Spotify and get the share link. \
After that you can also define whether your resulting playlist should be private or public.

## How the Import works
As soon as you click start, the import process will be started. First, if there are too many simultaneous imports, the new task is enqueued. \
Soundcore will lookup the provided playlist that is accessible via the provided url and fetches all available songs. After that, Soundcore will check for matches on the songs titles, artists and album names on the local database. All matches will then be added to the new playlist.