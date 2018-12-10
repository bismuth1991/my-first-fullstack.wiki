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
+ `/user/playlists/new` 
  + PlaylistForm
+ `/user/playlists/:playlistId/edit` 
  + PlaylistForm
+ `/user/playlists/:playlistId` 
  + PlaylistShow