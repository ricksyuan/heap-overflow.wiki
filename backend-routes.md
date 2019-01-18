# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up
+ `GET /api/users/:id` - show user
+ `GET /api/users/:id` - show user

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `questions`
+ `GET /api/questions` - returns questions (filtered by `data`/`params`)
+ `GET /api/questions/:id` - returns question
+ `POST /api/questions` - creates a question
+ `PATCH /api/questions/:id` - edit a question
+ `DELETE /api/questions/:id` - remove a question
are shown on a question