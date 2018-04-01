# Routes 
## Api Routing 

### Users
* `GET /api/users `
* Get user index for session dashboard 
* `POST /api/users `
* Create a new user
* `GET /api/users/:id `
* Get single user information 

### Session 
* `POST /api/session`
* Sign up or login session creation
* `DELETE /api/session`
* Remove session after logout 

### Photos 
* `GET /api/photos `
* Retrieve photo index page 
* `POST /api/photos `
* Uploading a photo 
* `GET /api/photos/:id `
* Retrieval of single photo 
* `PATCH /api/photos/:id `
* Update photo information
* `DELETE /api/photos/:id `
* Remove photo

### Albums 
* `GET /api/albums `
* Retrieve index of albums 
* `POST /api/albums `
* Create an album 
* `GET /api/albums/:id `
* Retrieve single album by id 
* `GET /api/albums/:id/photos/:id `
* Retrieve photo from album
* `PATCH /api/albums/:id `
* Update album information
* `DELETE /api/albums/:id `
* Remove an album

### Comments 
* `GET /api/photos/:id/comments `
* Retrieve all comments from single photo
* `POST /api/photos/:id/comments `
* Create a comment on a photo
* `GET /api/photos/:id/comments/:id `
* Get single comment from a single photo
* `PATCH /api/photos/:id/comments/:id `
* Update comment from photo if it belongs to a user 
* `DELETE /api/photos/:id/comments/:id `
* Remove a comment from a photo

### Tags 
* `GET /api/tags `
* Retrieve index of tags 
* `GET /api/photos/:id/tags `
* Retrieve all tags from a single photo
* `POST /api/photos/:id/tags `
* Create a tag on a photo
* `GET /api/tags/:id `
* Show tag information after user clicks on single tag 
* `GET /api/photos/:id/tags/:id `
* Get tags for a single photo through photo id 
* `DELETE /api/photos/:id/tags/:id `
* Remove tag from a photo 

***
## Front End Routing 
* `/`
* `/signup`
* `/login`
* `/user/:id`
* `/photo/new`
* `/comment/new`
* `/album/new`
* `/tag/new`



