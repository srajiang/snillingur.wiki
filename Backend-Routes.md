## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - create user

### `session`
* `POST /api/session` log in 
* `DELETE /api/session` log out

### `songs`
* `GET /api/songs/:songId` get song details
* `POST /api/songs/` create a new song
* `UPDATE /api/songs/:songId` edit a songs lyrics
> There is no delete feature for songs. 

### `artists`
* `GET /api/artists/:artistId` get artist details

### `artists`
* `GET /api/albums/:albumId` get album details

### `annotations`
* `GET /api/annotations/:annotId` get song annotation
* `POST /api/annotations/` create a song annotation

### `referents`
* `GET /api/referents/:refId` get referents
* `POST /api/referents` create a new referent 
