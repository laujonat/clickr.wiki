# **Schema Information**

[![schema ](https://i.imgur.com/sXp3yVV.png)](https://i.imgur.com/sXp3yVV.png)



## `users`
| column name     | data type  | details                   |
|-----------------|------------|---------------------------|
| `id`              | integer    | not null, primary key     |
| `email`           | string     | not null, indexed, unique |
| `username`        | string     | not null, indexed, unique |
| `password_digest` | string     | not null                  |
| `session_token`   | string     | not null, indexed, unique |
| `avatar_url`      | string     | not null                  |
| `created_at`      | datetime   | not null                  |
| `updated_at`      | datetime   | not null                  |
  * index on `username, unique: true`
  * index on `session_token, unique: true`

## `photos` 
| column name | data type  | details                         |
|-------------|------------|---------------------------------|
| `id`          | integer    | not null, primary key           |
| `user_id`     | integer    | not null, indexed, foreign key  |
| `photo_id`    | string     | not null, indexed, foreign key  |
| `description` | text       | not null                        |
| `album_id`    | integer    | not null, indexed, foreign key  |
| `created_at`  | datetime   | not null                        |
| `updated_at`  | datetime   | not null                        |

## `photos_albums`
| column name | data type  | details                         |
|-------------|------------|---------------------------------|
| `id`          | integer    | not null, primary key           |
| `album_id`    | integer    | not null, indexed, foreign key  |
| `photo_id`    | string     | not null, indexed, foreign key  |
| `created_at`  | datetime   | not null                        |
| `updated_at`  | datetime   | not null                        |


## `comments` 
| column name | data type  | details                         |
|-------------|------------|---------------------------------|
| `id`          | integer    | not null, primary key           |
| `photo_id`    | integer    | not null, indexed, foreign key  |
| `user_id`     | string     | not null, indexed, foreign key  |
| `body`        | text       | not null                        |
| `created_at`  | datetime   | not null                        |
| `updated_at`  | datetime   | not null                        |


## `albums` 
| column name | data type  | details                         |
|------------|------------|---------------------------------|
| `id`          | integer    | not null, primary key           |
| `user_id`     | integer    | not null, indexed, foreign key  |
| `description` | string     | not null                        |
| `name`        | string     | not null                        |
| `created_at`  | datetime   | not null                        |
| `updated_at`  | datetime   | not null                        |

## `tags`
| **column name** | **data type**  | **details**                         |
|-------------|------------|---------------------------------|
| `id`          | integer    | not null, primary key           |
| `user_id`     | integer    | not null, indexed, foreign key  |
| `photo_id`    | string     | not null, indexed, foreign key  |
| `body`        | string     | not null                        |
| `created_at`  | datetime   | not null                        |
| `updated_at`  | datetime   | not null                        |