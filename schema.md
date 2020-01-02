# users

column name   | data type | details|
------------- |-------------| -----|
`id`            | integer  | not null, primary key |
`username`      | string      |   not null, indexed, unique |
`top_critic`  | boolean | not null |
`password_digest` | string     |  not null |
`session_toke` |  string | not null, indexed, unique |
`created_at` | datetime | not null |
`updated_at` | datetime | not null |

* index on username, unique: true
* index on session_token, unique: true
* top_critic will in boolean true / false


# movies 
column name   | data type | details|
------------- |-------------| -----|
`id`          | integer | not null, primary key |
`title`        | string | not null |
`year`        | integer | not null |
`avg_rating` | integer |   (?)     |
`created_at` | datetime | not null |
`updated_at` | datetime | not null |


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

