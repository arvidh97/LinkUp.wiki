## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`

+ `GET /api/users/:id` - return user informations
+ `POST /api/users` - register a new user
+ `PATCH /api/users/:id` - update a users profile

### `session`

+ `GET /api/session` - restore session
+ `POST /api/session` - sign in
+ `DELETE /api/session` - sign out

### `posts`

+ `GET /api/posts` - return posts
+ `POST /api/posts` - creates a post
+ `DELETE /api/posts/:id` - deletes a post

### `comments` 

+ `GET /api/comments` - return comments
+ `POST /api/comments` - create a new comment
+ `DELETE/api/comments/:id` - delete a comment

### `likes`

+ `POST /api/likes` - likes an entity
+ `DElETE /api/likes/:id` - unlikes an entity



