# **Schema Information**

[![schema ](https://i.imgur.com/sXp3yVV.png)](https://i.imgur.com/sXp3yVV.png)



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