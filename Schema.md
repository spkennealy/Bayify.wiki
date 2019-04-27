# Database Schema

## `users`
| **column name**       | **data type** | **details**                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many:` `curated_playlists`, `playlist_follows`, `artist_follows`, `friends`
* `has_many:` `followed_playlists, through playlist_follows`
* `has_many:` `followed_artists, through artist_follows`

// Possible additions: user photos

## `artists`
| **column name**  | **data type** | **details**               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* index on `name`
* `has_many:` `albums`, `artist_follows`
* `has_many:` `followers, through artist_follows`

// Addition needed: artist photos

## `albums`
| **column name**  | **data type** | **details**                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `artist_id`  | integer   | not null, indexed, foreign key |
| `title`      | string    | not null                       |
| `year`       | integer   | not null                       |
| `genre`      | string    |                                |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `artist_id` references `artists`
* index on `artist_id`
* `has_many:` `tracks`
* `belongs_to:` `artist`

// Addition needed: album photos

## `tracks`
| **column name**  | **data type** | **details**                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `album_id`    | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `track_length`| integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `album_id` references `albums`
* index on `album_id`
* `belongs_to:` `album`
* `has_many:` `playlists_tracks`
* `has_many:` `playlists, through playlist_tracks`

// Need to add track_data or track_url

## `playlists`
| **column name**  | **data type** | **details**                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `curator_id` | integer   | not null, indexed, foreign key |
| `title`      | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `curator_id` references `users`
* index on `curator_id`
* `belongs_to:` `curator`
* `has_many:` `playlist_tracks`, `playlist_follows`
* `has_many:` `tracks, through playlist_tracks`
* `has_many:` `followers, through playlist_follows`

// Possible additions: playlist photos upload-able by user

----------------// edit below //----------------

## `podcast_episodes`
| **column name**  | **data type** | **details**                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `artist_id`  | integer   | not null, indexed, foreign key |
| `album_id`   | integer   | not null, indexed, foreign key |
| `title`      | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `album_id` references `albums` (albums will store a reference to each podcast episode from a certain podcast show)
* `artist_id` references `artists` (the creator of the podcast show)
* index on `artist_id` and `album_id`
* `belongs_to:` `artist`
* `belongs_to:` `album` (aka podcast)
* `has_many:` `playlist_tracks`, `playlist_follows`
* `has_many:` `tracks, through playlist_tracks`
* `has_many:` `followers, through playlist_follows`

----------------// ////////////// //----------------

## `playlist_tracks`
| **column name**   | **data type** | **details**                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `track_id`     | integer   | not null, indexed, foreign key |
| `playlist_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `track_id` references `tracks`
* `playlist_id` references `playlists`
* index on `track_id`
* index on `playist_id`
* joins table for tracks and playlists
* `belongs_to:` `track`
* `belongs_to:` `playlist`

## `playlist_followers`
| **column name**   | **data type** | **details**                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `follower_id` | integer   | not null, indexed, foreign key |
| `playlist_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `follower_id` references `users`
* `playlist_id` references `playlists`
* index on `follower_id`
* index on `playist_id`
* joins table for users and playlists
* `belongs_to:` `follower`
* `belongs_to:` `playlist`

## `artist_followers`
| **column name**   | **data type** | **details**                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `follower_id` | integer   | not null, indexed, foreign key |
| `artist_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `follower_id` references `users`
* `artist_id` references `artists`
* index on `follower_id`
* index on `[artist_id, :follower_id], unique: true`
* joins table for users and playlists
* `belongs_to:` `follower`
* `belongs_to:` `artist`

## `friends`
| **column name**  | **data type** | **details**                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `friend_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `user_id` references `users`
* `friend_id` references `users`
* index on `user_id`
* index on `friend_id`
* self-joins table
* `belongs_to:` `friend`
* `has_many:` `friends`

// Additional notes:
// Possibly remove friends table...
// Possibly add podcasts