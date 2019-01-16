# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `questions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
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

## `votes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed              |
| `question_id`     | integer   | not null, indexed, foreign key |
| `answer_id`       | integer   | not null, indexed, foreign key |
| `comment_id`      | integer   | not null, indexed, foreign key |
| `type`            | string    | not null                       |

+ `user_id` references `users`
+ `question_id` references `questions`
+ `answer_id` references `answers`
+ `comment_id` references `comments`
+ index on `:user_id`
+ index on `:question_id`
+ index on `:answer_id`
+ index on `:comment_id`
+ Only one of question, answer, comment should have a non-null value
+ `type` should take either UP or DOWN as values.

## `tags`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null, indexed              |

## `taggings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `tag_id`          | integer   | not null, indexed              |
| `question_id`     | integer   | not null, indexed              |

+ `tag_id` references `tags`
+ `question_id` references `questions`
+ index on `:tag_id`
+ index on `:question_id`

## `comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | string    | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `question_id`     | integer   | not null, indexed, foreign key |
| `answer_id`       | integer   | not null, indexed, foreign key |

+ `user_id` references `users`
+ `question_id` references `questions`
+ `answer_id` references `answers`
+ index on `:user_id`
+ index on `:question_id`
+ index on `:answer_id`



