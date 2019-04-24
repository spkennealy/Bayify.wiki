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

## `artists`
| **column name**  | **data type** | **details**               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* index on `name`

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

## `songs`
| **column name**  | **data type** | **details**                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `album_id`   | integer   | not null, indexed, foreign key |
| `title`      | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `album_id` references `albums`
* index on `album_id`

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

## `playlist_songs`
| **column name**   | **data type** | **details**                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `song_id`     | integer   | not null, indexed, foreign key |
| `playlist_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `song_id` references `songs`
* `playlist_id` references `playlists`
* index on `song_id`
* index on `playist_id`
* joins table for songs and playlists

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

## `friends`
| **column name**  | **data type** | **details**                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `friend_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `user_id` references `users`
* `freind_id` references `users`
* index on `user_id`
* index on `friend_id`
* self-joins table