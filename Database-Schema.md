# **Schema Information**

[![schema ](https://i.imgur.com/sXp3yVV.png)](https://i.imgur.com/sXp3yVV.png)



## User
| column_name     | data type  | details                   |
|-----------------|------------|---------------------------|
| id              | integer    | not null, primary key     |
| email           | string     | not null, indexed, unique |
| username        | string     | not null, indexed, unique |
| password_digest | string     | not null                  |
| session_token   | string     | not null, indexed, unique |
| avatar_url      | string     | not null                  |
| created_at      | datetime   | not null                  |
| updated_at      | datetime   | not null                  |

## Photo 
| column_name | data type  | details                         |
|-------------|------------|---------------------------------|
| id          | integer    | not null, primary key           |
| user_id     | integer    | not null, indexed, foreign key  |
| photo_id    | string     | not null, indexed, foreign key  |
| description | string     | not null                        |
| album_id    | integer    | not null, indexed, foreign key  |
| created_at  | datetime   | not null                        |
| updated_at  | datetime   | not null                        |

## PhotosAlbums
| column_name | data type  | details                         |
|-------------|------------|---------------------------------|
| id          | integer    | not null, primary key           |
| album_id    | integer    | not null, indexed, foreign key  |
| photo_id    | string     | not null, indexed, foreign key  |
| created_at  | datetime   | not null                        |
| updated_at  | datetime   | not null                        |


## Comment 
| column_name | data type  | details                         |
|-------------|------------|---------------------------------|
| id          | integer    | not null, primary key           |
| photo_id    | integer    | not null, indexed, foreign key  |
| user_id     | string     | not null, indexed, foreign key  |
| body        | string     | not null                        |
| created_at  | datetime   | not null                        |
| updated_at  | datetime   | not null                        |


## Album 
| column_name | data type  | details                         |
|-------------|------------|---------------------------------|
| id          | integer    | not null, primary key           |
| user_id     | integer    | not null, indexed, foreign key  |
| photo_id    | string     | not null, indexed, foreign key  |
| description | string     | not null                        |
| name        | string     | not null                        |
| created_at  | datetime   | not null                        |
| updated_at  | datetime   | not null                        |

## Tag
| column_name | data type  | details                         |
|-------------|------------|---------------------------------|
| id          | integer    | not null, primary key           |
| user_id     | integer    | not null, indexed, foreign key  |
| photo_id    | string     | not null, indexed, foreign key  |
| body        | string     | not null                        |
| created_at  | datetime   | not null                        |
| updated_at  | datetime   | not null                        |