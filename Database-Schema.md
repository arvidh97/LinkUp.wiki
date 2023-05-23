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

## `comments`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | bigint    | not null, primary key          |
| `body`         | text      | not null                       |
| `post_id`      | bigint    | not null, indexed, foreign key |
| `commenter_id` | string    | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null, indexed, unique      |

## `posts`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `body`       | text      | not null                       |
| `author_id`  | bigint    | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null, indexed, unique      |

## `likes`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `post_id`    | bigint    | not null, indexed, foreign key |
| `user_id`    | bigint    | not null, indexed, foreign key |

## `connections`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `user1_id`   | bigint    | not null, indexed, foreign key |
| `user2_id`   | bigint    | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null, indexed, unique      |

## `messages` 

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `body`        | text      | not null                       |
| `user1_id`    | bigint    | not null, indexed, foreign key |
| `receiver_id` | bigint    | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null, indexed, unique      |
