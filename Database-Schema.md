# **Schema Information**
[![Database Schema](https://i.imgur.com/oDK6nuV.png)](https://camo.githubusercontent.com/6454c8350d70466e77f2802264c6c829d9da0152/68747470733a2f2f692e696d6775722e636f6d2f6f444b366e75562e706e67)
## User
* `user_id` PK int 
* `email` string 
* `photo_id` int FK - Photo.id 
* `comment_id` int FK - Comment.id 
* `tag_id` int FK - Tag.id 
* `album_id` int FK - Album.id 


## Photo 
* `id` PK int 
* `photo_url` string 
* `description` string
* `tag_id` int FK - Tag.id 
* `comment_id` int FK - Comment.id 


## Comment 
* `id` PK int
* `body` string 


## Album 
* `id` PK int
* `name` string 
* `description` string
* `photo_id` int FK - Photo.id 

## Tag
* `id` PK int 
* `body` string