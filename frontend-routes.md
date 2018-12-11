# Components
+ Root
  + App
    + Navbar 
    + MainPage
    + AudioPlayer

# Routes
## Home
+ `/`
  + SongIndex
    + SongIndexItem
  + AudioPlayer
    + SongList
      + SongListItem
    + AudioUI

## Session
+ `/login` 
  + SessionForm
+ `/signup` 
  + SessionForm

## User's page
+ `/user` 
  + ProfileComponent
+ `/playlists/new` 
  + PlaylistForm
+ `/playlists/:playlistId/edit` 
  + PlaylistForm
+ `/playlists/:playlistId` 
  + PlaylistShow