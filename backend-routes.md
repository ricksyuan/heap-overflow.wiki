# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` (#index) list users, filterable by query string tab parameter
  - tab can take values of reputation, newusers, voters, editors, or moderators
+ `GET /api/users/:id` (#show) show user-related info
+ `POST /api/users` (#create) sign up new user
+ `PATCH /api/users/:id` (#update) edit user
+ `DELETE /api/users/:id` (#destroy) delete user

### `session`
+ `POST /api/session` (session#create) login user
+ `DELETE /api/session` (session#destroy) logout user

### `questions`
+ `GET /api/questions` (#index) return questions, filterable by query string tab parameter`params`)
+ `GET /api/questions/:id` (#show) return question, along with associated answers, comments, and other data
+ `POST /api/questions` (#create) create a question
+ `PATCH /api/questions/:id` (#update) edit a question
+ `DELETE /api/questions/:id` (#destroy) remove a question

### `answers`
+ `POST /api/answer` (#create) create answer
+ `PATCH /api/answer/:id` (#update) update answer
+ `DELETE /api/answer/:id` (#destroy) delete answer
  - Answers do not need to be read individually

### `comments`
+ `POST /api/comments` (#create) create comment
+ `DELETE /api/comments/:id` (#delete) remove comment
+ `PATCH /api/comments/:id` (#update) edit comment

### `votes`
+ `POST /api/votes` (#create) create vote
  - Should modify user reputation
+ `DELETE /api/votes/#id` (#destroy) remove vote
  - Do not need to modify votes

### `tags`
+ `POST /api/tags` (#create) create tag
+ `DELETE /api/tags:id` (#create) remove tag