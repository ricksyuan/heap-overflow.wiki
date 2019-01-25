# Database Schema


## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `display_name`    | string    | not null                  |
| `photo_id`        | integer   |                           |
| `reputation`      | integer   | not null, default=0       |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on unique `email`
+ index on unique `display_name`
  - does not need to be null
  - validations:
    * Display Name must be at least 3 characters
    * Display Name can only contain letters, digits, spaces, apostrophes or hyphens and must start with a letter or digit
+ index on unique `session_token`
+ user may not have a photo

## `questions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `asker_id`           | integer   | not null, indexed              |
| `editor_id`          | integer   | not null, indexed              |
| `views`              | integer   | not null                       |
| `title`              | string    | not null, indexed              |
| `body`               | string    | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `asker_id` references `users`
+ `editor_id` references `users`
+ index on `asker_id`
+ index on `editor_id`
+ index on `title`
+ index on `body`
+ belongs to `asker`
+ belongs to `updater`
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
| `answerer_id`     | integer   | not null, indexed, foreign key |
| `editor_id`       | integer   | not null, indexed, foreign key |
| `question_id`     | integer   | not null, indexed, foreign key |
| `accepted`        | boolean   | not null                       |
| `body`            | string    | not null                       |
| `answered_at`     | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `answerer_id` references `users`
+ `editor_id` references `users`
+ `question_id` references `questions`
+ index on `answerer_id`
+ index on `editor_id`
+ index on `question_id`
+ belongs to `answerer`
+ belongs to `updater`
+ belongs to `question`
+ has many `comments` as `commentable`


## `votes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `voter_id`        | integer   | not null, indexed, foreign_key |
| `votable_id`      | integer   | not null, indexed              |
| `votable_type`    | string    | not null, indexed              |
| `vote_type`       | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `voter_id` references `users`
+ `votable` polymorphic association allows `votes` for `questions`, `answers`, and `comments`
+ `vote_type` takes either "UP" or "DOWN" as values
+ index on `voter_id`
+ index on `votable_id`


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
+ index on `tag_id`
+ index on `question_id`
+ belongs to `tag`
+ belongs to `question`


## `comments`
| column name         | data type | details                        |
|:--------------------|:---------:|:-------------------------------|
| `id`                | integer   | not null, primary key          |
| `commenter_id`      | integer   | not null, indexed, foreign key |
| `commentable_id`    | integer   | not null, indexed              |
| `commentable_type`  | string    | not null, indexed              |
| `body`              | string    | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

+ `commenter_id` references `users`
+ index on `commenter_id`
+ `commentable` polymorphic association allows `comments` for `questions` and `answers`


## `badges`
| column name         | data type | details                        |
|:--------------------|:---------:|:-------------------------------|
| `id`                | integer   | not null, primary key          |
| `user_id`           | integer   | not null, indexed, foreign key |
| `badge_type`        | string    | not null                       |

+ `user_id` references `users`
+ index on `user_id`

## `user_badges`
| column name         | data type | details                        |
|:--------------------|:---------:|:-------------------------------|
| `id`                | integer   | not null, primary key          |
| `user_id`           | integer   | not null, indexed, foreign key |
| `badge_id`          | string    | not null, indexed, foreign key |
+ `user_id` references `users`
+ `badge_id` references `badges`
+ index on `user_id`
+ index on `badge_id`


## `badges`
| column name         | data type | details                        |
|:--------------------|:---------:|:-------------------------------|
| `id`                | integer   | not null, primary key          |
| `title`             | string    | not null,                      |
| `description`       | string    | not null,                      |