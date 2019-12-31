# Database Schema

### `users`

| column name     | data type     | details                   |
| -------------   |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| username        | string        | not null, indexed, unique |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null                  |
| session_token   | string        | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| updated_at      | datetime      | not null                  |

### `artists`

| column name     | data type     | details                   |
| -------------   |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| name            | string        | not null, indexed         |

### `albums`

| column name     | data type     | details                   |
| -------------   |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| title           | string        | not null, indexed         |
| release_date    | string        | not null                  |
| artist_id       | integer       | not null, foreign key     |

### `songs`

| column name     | data type     | details                   |
| -------------   |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| title           | string        | not null, indexed         |
| body            | text          | not null                  |
| album_id        | integer       | not null, foreign key     |

### `annotations`
> An annotation is a piece of content attached to a part of a document. The part of a document that an annotation is attached to is called a referent.

| column name     | data type     | details                   |
| -------------   |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| body            | text          | not null                  |
| referent_id     | integer       | not null, foreign key     |
| annotator_id    | integer       | not null, foreign key     |

### `referents`
> Referents are the sections of a piece of content to which annotations are attached.

| column name     | data type     | details                   |
| -------------   |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| fragment        | text          | not null                  |
| song_id         | integer       | not null                  |
