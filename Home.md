# Users


| column name     | data type     | details                    |
| -------------   |:-------------:| -------------------------  |
| id              | integer       | not null, primary key      |
| username        | string        | not null, indexed, unique  |
| email           | string        | not null, indexed, unique  |
| password_digest | string        | not null                   |
| session_token   | string        | not null, indexed, unique  |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

# Questions


| column name     | data type     | details                    |
| -------------   |:-------------:| -------------------------  |
| id              | integer       | not null, primary key      |
| author_id       | integer       | not null, indexed, unique  |
| title           | string        | not null                   |
| body            | text          | not null                   |
| created_at      | datetime      | not null                   |
| updated_at      | datetime      | not null                   |

* author_id references users
* index on author_id


 