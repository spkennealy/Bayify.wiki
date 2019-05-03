# Database Schema

## `users`
| **column name**   | **data type** | **details**           |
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
* `has_many:` `curated_playlists`, `playlist_follows`, `artist_follows`, `album_follows`, `track_follows`, `friends`
* `has_many:` `followed_playlists, through playlist_follows`
* `has_many:` `followed_artists, through artist_follows`
* `has_many:` `followed_albums, through album_follows`
* `has_many:` `followed_tracks, through track_follows`
* `has_many:` `followed_podcasts`
* `belongs_to:` `friend`
* `has_one_attached:` `profile_photo`

## `artists`
| **column name**  | **data type** | **details**   |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* index on `name`
* `has_many:` `albums`, `artist_follows`
* `has_many:` `followers, through artist_follows`
* `has_one_attached:` `artist_photo`

## `albums`
| **column name**  | **data type** | **details**            |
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
* `has_many:` `album_follows`
* `has_many:` `followers, through album_follows`
* `has_one_attached:` `album_photo`

## `tracks`
| **column name**  | **data type** | **details**             |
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
* `has_many:` `track_follows`
* `has_many:` `followers, through track_follows`
* `has_one_attached:` `track`

## `playlists`
| **column name**  | **data type** | **details**            |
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
* `has_one_attached:` `photo`

## `podcast_episodes`
| **column name**  | **data type** | **details**            |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `podcast_id` | integer   | not null, indexed, foreign key |
| `title`      | string    | not null                       |
| `episode_length`| integer   | not null                    |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `podcast_id` references `podcasts`
* index on `podcast_id`
* `belongs_to:` `podcast`

## `podcasts`
| **column name**  | **data type** | **details**            |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `artist_id`  | integer   | not null, indexed, foreign key |
| `show_title` | string    | not null, indexed              |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `artist_id` references `artists` (the creator of the podcast show)
* index on `artist_id` and `show_title`
* `belongs_to:` `artist`
* `has_many:` `podcast_episodes`
* `has_many:` `followers`

## `podcast_followers`
| **column name**   | **data type** | **details**            |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `follower_id` | integer   | not null, indexed, foreign key |
| `podcast_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `follower_id` references `users`
* `podcast_id` references `podcasts`
* index on `follower_id`
* index on `podcast_id`
* joins table for users and podcasts
* `belongs_to:` `follower`
* `belongs_to:` `podcast`

## `playlist_tracks`
| **column name**   | **data type** | **details**            |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `track_id`    | integer   | not null, indexed, foreign key |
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
| **column name**   | **data type** | **details**            |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `follower_id` | integer   | not null, indexed, foreign key |
| `playlist_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `follower_id` references `users`
* `playlist_id` references `playlists`
* index on `[follower_id, playlist_id]`, `unique: true`
* index on `playlist_id`
* joins table for users and playlists
* `belongs_to:` `follower`
* `belongs_to:` `playlist`

## `artist_followers`
| **column name**   | **data type** | **details**            |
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

## `album_followers`
| **column name**   | **data type** | **details**            |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `follower_id` | integer   | not null, indexed, foreign key |
| `album_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `follower_id` references `users`
* `album_id` references `albums`
* index on `follower_id`
* index on `[album_id, :follower_id], unique: true`
* joins table for users and albums
* `belongs_to:` `follower`
* `belongs_to:` `album`


## `track_followers`
| **column name**   | **data type** | **details**            |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `follower_id` | integer   | not null, indexed, foreign key |
| `track_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `follower_id` references `users`
* `track_id` references `tracks`
* index on `[follower_id, track_id]`, `unique: true`
* index on `track_id`
* joins table for users and tracks
* `belongs_to:` `follower`
* `belongs_to:` `track`

## `friends`
| **column name**  | **data type** | **details**            |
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