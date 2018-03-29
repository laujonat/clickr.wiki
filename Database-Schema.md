# **Schema Information**

[![schema ](https://i.imgur.com/sXp3yVV.png)](https://i.imgur.com/sXp3yVV.png)



## User
* `id` PK int 
* `email` string 
* `password_digest` string 
* `session_token` string 
* `created_at` datetime 
* `updated_at` datetime 

## Photo 
* `id` PK int 
* `user_id` int FK - User.id 
* `photo_url` string 
* `description` string
* `album_id` int FK - Album.id 
* `created_at` datetime 
* `updated_at` datetime 

## PhotosAlbums
* `id` PK int
* `photo_id` int FK - Photo.id 
* `album_id` int FK - Album.id 
* `created_at` datetime 
* `updated_at` datetime 


## Comment 
* `id` PK int
* `photo_id` int FK - Photo.id 
* `user_id` int FK - User.id 
* `body` string 
* `created_at` datetime 
* `updated_at` datetime 


## Album 
* `id` PK int
* `name` string 
* `user_id` int FK - User.id
* `description` string
* `photo_id` int FK - Photo.id 
* `created_at` datetime 
* `updated_at` datetime 

## Tag
* `id` PK int 
* `photo_id` int FK - Photo.id 
* `user_id` int FK - User.id 
* `body` string 
* `created_at` datetime 
* `updated_at` datetime 