# Database Schema

### `users`

| column name     | data type     | details                   |
| -------------   |:-------------:| -------------------------:|
| `id`            | integer       | not null, primary key     |
| `username`      | string        | not null, indexed, unique |
| `email`         | string        | not null, indexed, unique |
| `password_digest`| string        | not null                  |
| `session_token` | string        | not null, indexed, unique |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |


### `artists`
> Creator(s) of one or more songs

| column name     | data type     | details                   |
| -------------   |:-------------:| -------------------------:|
| `id`            | integer       | not null, primary key     |
| `name`          | string        | not null, indexed         |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

### `albums`
> Has many songs, belongs to an artist

| column name     | data type     | details                   |
| -------------   |:-------------:| -------------------------:|
| `id`            | integer       | not null, primary key     |
| `title`         | string        | not null, indexed         |
| `release_date`  | string        | not null                  |
| `artist_id`     | integer       | not null, foreign key     |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

* `artist_id` references `artists`

### `songs`
> A song is a document hosted by the app. It is usually music lyrics.

| column name     | data type     | details                   |
| -------------   |:-------------:| -------------------------:|
| `id`            | integer       | not null, primary key     |
| `title`         | string        | not null, indexed         |
| `body`          | array         | not null                  |
| `album_id`      | integer       | not null, foreign key     |
| `artist_id`     | integer       | not null, foreign key     |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

* `album_id` references `albums`
* `artist_id` references `artists`

### `annotations`
> An annotation is a piece of content attached to a part of a document. The part of a document that an annotation is attached to is called a referent.

| column name     | data type     | details                   |
| -------------   |:-------------:| -------------------------:|
| `id`            | integer       | not null, primary key     |
| `body`          | text          | not null                  |
| `referent_id`   | integer       | not null, foreign key     |
| `annotator_id`  | integer       | not null, foreign key     |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

* `referent_id` references `referents`
* `annotator_id` references `users`

### `referents`
> Referents are the sections of a piece of content to which annotations are attached.

| column name     | data type     | details                   |
| -------------   |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| fragment_range_start  | array   | not null                  |
| fragment_range_end  | array     | not null                  |
| song_id         | integer       | not null                  |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

* `song_id` references `songs`
* `fragment_range` has the range of keys representing song lines of the referent. 