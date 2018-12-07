## `users`
column name       |  data type  |       details
------------------|-------------|-----------------
`id`              | integer     | primary key, not null
`email`           | string      | not null, unique, indexed 
`password_digest` | string      | not null
`session_token`   | string      | not null, unique, indexed
`created_at`      | datetime    | not null
`updated_at`      | datetime    | not null

## `songs`
column name   |   data type   |   details
--------------|---------------|-----------------
`id`          | integer       | primary key, not null
`title`       | string        | not null, indexed 
`on_playlist  | boolean       | default: false, inclusion: { in: ["true", "false"] }
`album_id`    | integer       | indexed, foreign key
`artist_id`   | integer       | indexed, foreign key
`created_at`  | datetime      | not null
`updated_at`  | datetime      | not null
+ on_playlist `default: false, inclusion: { in: ["true", "false"] }`

## `artists`
column name   |   data type   |   details
--------------|---------------|-----------------
`id`          | integer       | primary key, not null 
`name`        | string        | not null, indexed 
`created_at`  | datetime      | not null
`updated_at`  | datetime      | not null

## `albums`
column name   |   data type   |   details
--------------|---------------|-----------------
`id`          | integer       | primary key, not null
`name`        | string        | not null, indexed 
`created_at`  | datetime      | not null
`updated_at`  | datetime      | not null
 
## `tags`
column name   |   data type   |   details
--------------|---------------|-----------------
`id`          | integer       | primary key, not null 
`name`        | string        | not null, unique, indexed 
`created_at`  | datetime      | not null
`updated_at`  | datetime      | not null

## `taggings`
column name   |   data type   |   details
--------------|---------------|-----------------
`id`          | integer       | primary key, not null 
`song_id`     | integer       | foreign key, not null, indexed 
`tag_id`      | integer       | foreign key, not null, indexed
`created_at`  | datetime      | not null
`updated_at`  | datetime      | not null
+ index on `[:song_id, :tag_id], unique: true`

## `playlists`
column name   |   data type   |   details
--------------|---------------|-----------------
`id`          | integer       | primary key, not null
`name`        | string        | not null, unique, indexed 
`created_at`  | datetime      | not null
`updated_at`  | datetime      | not null

## `song_playlists`
column name   |   data type   |   details
--------------|---------------|-----------------
`id`          | integer       | primary key, not null 
`song_id`     | integer       | foreign key, not null, indexed 
`playlist_id` | integer       | foreign key, not null, indexed
`created_at`  | datetime      | not null
`updated_at`  | datetime      | not null
+ index on `[:song_id, :playlist_id], unique: true`