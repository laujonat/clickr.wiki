# **Schema Information**

[![schema ](https://i.imgur.com/sXp3yVV.png)](https://i.imgur.com/sXp3yVV.png)



## `users`
| column name     | data type  | details                   |
|-----------------|------------|---------------------------|
| `id`              | integer    | not null, primary key     |
| `email`           | string     | not null, indexed, unique |
| `username`        | string     | not null, indexed, unique |
| `fname`        | string     | not null |
| `lname`        | string     | optional |
| `password_digest` | string     | not null                  |
| `session_token`   | string     | not null, indexed, unique |
| `avatar_url`      | string     | not null                  |
| `cover_photo`      | string     | not null                  |
| `created_at`      | datetime   | not null                  |
| `updated_at`      | datetime   | not null                  |
  * index on `username, unique: true`
  * index on `session_token, unique: true`

## `photos` 
| column name | data type  | details                         |
|-------------|------------|---------------------------------|
| `id`          | integer    | not null, primary key           |
| `user_id`     | integer    | not null, indexed, foreign key  |
| `photo_url`          | string    | optional           |
| `title` | string       | not null                        |
| `description` | text       | not null                        |
| `created_at`  | datetime   | not null                        |
| `updated_at`  | datetime   | not null                        |
  * `user_id` references `users`
  * index on `album_id`

## `album_photos`
| column name | data type  | details                         |
|-------------|------------|---------------------------------|
| `id`          | integer    | not null, primary key           |
| `album_id`    | integer    | not null, indexed, foreign key  |
| `photo_id`    | string     | not null, indexed, foreign key  |
| `created_at`  | datetime   | not null                        |
| `updated_at`  | datetime   | not null                        |
  * `album_id` references `albums` 
  * `photo_id` references `photos`
  * index on `[:album_id, :photo_id], unique: true`

## `comments` 
| column name | data type  | details                         |
|-------------|------------|---------------------------------|
| `id`          | integer    | not null, primary key           |
| `photo_id`    | integer    | not null, indexed, foreign key  |
| `user_id`     | string     | not null, indexed, foreign key  |
| `body`        | text       | not null                        |
| `created_at`  | datetime   | not null                        |
| `updated_at`  | datetime   | not null                        |
  * `photo_id` references `photos` 
  * `user_id` references `users`
  * index on `user_id`

## `albums` 
| column name | data type  | details                         |
|------------|------------|---------------------------------|
| `id`          | integer    | not null, primary key           |
| `user_id`     | integer    | not null, indexed, foreign key  |
| `description` | text     | not null                        |
| `album_cover` | string     | not null                        |
| `name`        | string     | not null, indexed                        |
| `created_at`  | datetime   | not null                        |
| `updated_at`  | datetime   | not null                        |
  * `user_id` references `users`
  * index on `user_id`
  * index on `[:user_id, :name], unique: true`

## `tags`
| **column name** | **data type**  | **details**                         |
|-------------|------------|---------------------------------|
| `id`          | integer    | not null, primary key           |
| `user_id`     | integer    | not null, indexed, foreign key  |
| `photo_id`    | string     | not null, indexed, foreign key  |
| `body`        | string     | not null, indexed                        |
| `created_at`  | datetime   | not null                        |
| `updated_at`  | datetime   | not null                        |
  * `user_id` references `users`
  * `photo_id` references `photos`
  * index on `[:photo_id, :body], unique: true`

