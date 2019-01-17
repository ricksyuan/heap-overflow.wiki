# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `reputation`      | integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `questions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `views`              | integer   | not null                       |
| `asker_id`           | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `asker_id` references `users`
+ index on `asker_id`
+ belongs to `asker`
+ has many `votes`
+ has many `answers`
+ has many `answerers` through `answers`
+ has many `comments` as `commentable`
+ has many `taggings`
+ has many `tags` through `taggings`
  
## `answers`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | integer   | not null                       |
| `answerer_id`     | integer   | not null, indexed, foreign key |
| `question_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `answerer_id` references `users`
+ `question_id` references `questions`
+ index on `user_id`
+ index on `question_id`
+ belongs to `answerer`
+ belongs to `question`
+ has many `comments` as `commentable`


## `votes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `votable_id`      | integer   | not null, indexed              |
| `votable_type`    | string    | not null, indexed              |
| `voter_id`        | integer   | not null, indexed, foreign_key |
| `vote_type`       | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `voter_id` references `users`
+ `votable` polymorphic association allows `votes` for `questions`, `answers`, and `comments`
+ `vote_type` takes either "UP" or "DOWN" as values
+ index on `:voter_id`
+ index on `:votable_id`

## `tags`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null, indexed              |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ has many `taggings`
+ has many `questions` through `taggings`

## `taggings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `tag_id`          | integer   | not null, indexed, foreign key |
| `question_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `tag_id` references `tags`
+ `question_id` references `questions`
+ index on `:tag_id`
+ index on `:question_id`
+ belongs to `tag`
+ belongs to `question`

## `comments`
| column name         | data type | details                        |
|:--------------------|:---------:|:-------------------------------|
| `id`                | integer   | not null, primary key          |
| `body`              | string    | not null                       |
| `commentable_id`    | integer   | not null, indexed              |
| `commentable_type`  | string    | not null, indexed              |
| `commenter_id`      | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

+ `commenter_id` references `users`
+ index on `:commenter_id`
+ `commentable` polymorphic association allows `comments` for `questions` and `answers`


