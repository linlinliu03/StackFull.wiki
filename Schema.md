# `users`

| column name       | data type     | details                    |
| -------------     |:-------------:| -------------------------: |
| `id`              | integer       | not null, primary key      |
| `username`        | string        | not null, indexed, unique  |
| `email`           | string        | not null, indexed, unique  |
| `password_digest` | string        | not null                   |
| `session_token`   | string        | not null, indexed, unique  |
| `created_at`      | datetime      | not null                   |
| `updated_at`      | datetime      | not null                   |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

# `questions`

| column name       | data type     | details                         |
| -------------     |:-------------:| -------------------------       |
| `id`              | integer       | not null, primary key           |
| `author_id`       | integer       | not null, indexed, foreign key  |
| `title`           | string        | not null                        |
| `body`            | text          | not null                        |
| `created_at`      | datetime      | not null                        |
| `updated_at`      | datetime      | not null                        |

* `author_id` references users
* index on `author_id`

# `answers`

| column name       | data type     | details                         |
| -------------     |:-------------:| -------------------------       |
| `id`              | integer       | not null, primary key           |
| `user_id`         | integer       | not null, indexed, foreign key  |
| `body`            | text          | not null                        |
| `question_id`     | integer       | not null, indexed, foreign key  |
| `created_at`      | datetime      | not null                        |
| `updated_at`      | datetime      | not null                        |

* `user_id` references users
* `question_id` references questions
* index on `user_id`
* index on `question_id`

# `upvotes`

| column name       | data type     | details                         |
| -------------     |:-------------:| -------------------------       |
| `id`              | integer       | not null, primary key           |
| `user_id`         | integer       | not null, indexed, foreign key  |
| `answer_id`       | integer       | not null, indexed, foreign key  |
| `created_at`      | datetime      | not null                        |
| `updated_at`      | datetime      | not null                        |

* `user_id` references users
* `answer_id` references answers
* index on `user_id`
* index on `[:answer_id, :user_id]`, unique: true

// We don't need a separate index for answer_id or user_id because the first index adds it for us.

# `downvotes`

| column name       | data type     | details                         |
| -------------     |:-------------:| -------------------------       |
| `id`              | integer       | not null, primary key           |
| `user_id`         | integer       | not null, indexed, foreign key  |
| `answer_id`       | integer       | not null, indexed, foreign key  |
| `created_at`      | datetime      | not null                        |
| `updated_at`      | datetime      | not null                        |

* `user_id` references users
* `answer_id` references answers
* index on `user_id`
* index on `[:answer_id, :user_id]`, unique: true

// We don't need a separate index for answer_id or user_id because the first index adds it for us.

