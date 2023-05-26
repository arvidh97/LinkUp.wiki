## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `title`           | string    | not null                  |
| `bio`             | text      | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email`,`session_token`
+ `has_many` posts, comments, likes, messages

## `comments`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | bigint    | not null, primary key          |
| `body`         | text      | not null                       |
| `post_id`      | bigint    | not null, indexed, foreign key |
| `commenter_id` | string    | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

+ index on `post_id`, `commenter_id`
+ `post_id` references posts
+ `commenter_id` references users
+ `belongs_to` commenter, post
+ `has_many` likes

## `posts`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `body`       | text      | not null                       |
| `author_id`  | bigint    | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ index on `author_id`
+ `author_id` references users
+ `belongs_to` author
+ `has_many` likes

## `likes`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `post_id`    | bigint    | not null, indexed, foreign key |
| `user_id`    | bigint    | not null, indexed, foreign key |

+ index on `post_id`, `user_id` 
+ `post_id` references posts
+ `user_id` references users
+ `belongs_to` liker, posts

## `connections`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `user1_id`   | bigint    | not null, indexed, foreign key |
| `user2_req`  | bigint    | not null, indexed, foreign key |
| `accepted`   | boolean   | not null
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ index on `user1_id`, `user2_id`
+ `user1_id`, `user2_id` references users

## `messages` 

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `body`        | text      | not null                       |
| `user1_id`    | bigint    | not null, indexed, foreign key |
| `receiver_id` | bigint    | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null, indexed, unique      |

+ index on `user1_id`, `receiver_id`
+ `user1_id`, `receiver_id` references user
