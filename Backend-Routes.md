## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of followed artists, followed/created playlists, saved songs, saved albums, and followed podcasts
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `playlists`
* `GET /api/playlists` - returns playlist index
* `GET /api/playlists/:id` - returns selected playlist
* `POST /api/playlists` - creates a playlist
* `PATCH /api/playlists/:id` - edit a playlist
* `DELETE /api/playlists/:id` - delete a playlist

### `artists`
* `GET /api/artists` - returns artist index
* `GET /api/artists/:id` - returns selected artist

### `albums`
* `GET /api/albums` - returns album index
* `GET /api/albums/:id` - returns selected album

### `podcasts`
* `GET /api/podcasts` - returns podcast index
* `GET /api/podcasts/:id` - returns selected podcast

Note: Tracks does not have a `GET` route because, the tracks will be requested along with `users`, `artists`, `albums`, or `playlists`.