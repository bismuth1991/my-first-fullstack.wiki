# HTML
+ `GET /StaticPagesController#oot`

# API Endpoints
## users
+ `POST /api/users` - Sign Up

## session
+ `POST /api/session` - Log in
+ `DELETE /api/session` - Log out

## songs
+ `GET /api/songs`
+ `GET /api/song/:id`

## artists
+ `GET /api/artists`
+ `GET /api/artists/:id`

## albums
+ `GET /api/albums`
+ `GET /api/album/:id`

# tags 
+ `GET /api/tags`
+ `GET /api/tags/:id`

# playlists 
```rb
# still deciding if playlists should be nested under user
```
+ `GET /api/playlists`
+ `GET /api/playlists/:id`
+ `POST /api/playlists` - Create new playlist
+ `DELETE /api/playlists/:id` - Remove playlist
+ `PATCH /api/playlists/:id` - Rename playlist

# song_playlists
+ `POST /api/song_playlists` - Add song to playlist
+ `DELETE /api/song_playlists` - Remove song from playlist