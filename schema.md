# users

column name   | data type | details|
------------- |-------------| -----|
`id`            | integer  | not null, primary key |
`username`      | string      |   not null, indexed, unique |
`password_digest` | string     |  not null |
`session_toke` |  string | not null, indexed, unique |
`created_at` | datetime | not null |
`updated_at` | datetime | not null |

* index on username, unique: true
* index on session_token, unique: true


# movies / TV shows(?)
column name   | data type | details|
------------- |-------------| -----|
`id`          | integer | not null, primary key |
`info`        | text | not null |
`rating`      | integer | not null |

* rating at this point is unsure how to do it for now
* info column might change to tables like: actors, casting, yr


# reviews

column name   | data type | details|
------------- |-------------| -----|
`id`           | integer  | not null, primary key |
`body`      | text      |   not null |
`rating`   | integer | not null |
`author_id` | integer     |  not null, indexed, foreign key |
`movie_id` | integer | not null, indexed, foreign key |
`created_at` | datetime | not null |
`updated_at` | datetime | not null |

* author_id references users
* movie_id references movies
* index on [:author_id, :movie_id], unique: true

