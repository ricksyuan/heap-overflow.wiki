# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
  
## `questions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`               | string    | not null                       |
| `body`               | string    | not null                       |
| `user_id`            | integer   | not null, indexed              |

+ `user_id` references `users`
+ index on `user_id`
  
## `answers`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | integer   | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `question_id`     | integer   | not null, indexed, foreign key |

+ `user_id` references `users`
+ `question_id` references `questions`
+ index on `:user_id`
+ index on `:question_id`

## `question_votes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed              |
| `question_id`     | integer   | not null, indexed, foreign key |
| `vote_value`      | integer   | not null                       |

+ `user_id` references `users`
+ `question_id` references `questions`
+ index on `:user_id`
+ index on `:question_id`

## `answer_votes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed              |
| `answer_id`       | integer   | not null, indexed, foreign key |
| `vote_value`      | integer   | not null                       |

+ `user_id` references `users`
+ `answer_id` references `answers`
+ index on `:user_id`
+ index on `:answer_id`







