# Routes 
## Front End Routing 
* `/`
  * Root front end route (static)
* `/signup`
  * User sign up form route to session creation
* `/login`
  * User login form route to session creation
* `/dashboard`
  * Main user dashboard feed after displayed after login 
* `/user/:user_id`
  * Show route for single user 
* `/photo/new`
  * Route to create new photo
* `/photo/:photo_id`
  * Show route for single photo
* `/comment/new`
  * Route to create new photo
* `/album/new`
  * Route to create new album
* `/album/:album_id`
  * Show route for single photo
* `/tag/new`
  * Route to create new tag
* `/tag/:tag_id`
  * Show route for single tag

## Api Routing 
### Users
* `GET /api/users `
  * Get user index for session dashboard 
* `POST /api/users `
  * Create a new user
* `GET /api/users/:user_id `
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
* `GET /api/photos/:photo_id `
  * Retrieval of single photo 
* `PATCH /api/photos/:photo_id `
  * Update photo information
* `DELETE /api/photos/:photo_id `
  * Remove photo

### Albums 
* `GET /api/albums `
  * Retrieve index of albums 
* `POST /api/albums `
  * Create an album 
* `GET /api/albums/:album_id `
  * Retrieve single album by id 
* `PATCH /api/albums/:album_id `
  * Update album information
* `DELETE /api/albums/:album_id `
  * Remove an album

### Comments 
* `GET /api/photos/:photo_id/comments `
  * Retrieve all comments from single photo
* `POST /api/photos/:photo_id/comments `
  * Create a comment on a photo
* `PATCH /api/comments/:comment_id `
  * Update comment from photo if it belongs to a user 
* `DELETE /api/comments/:comment_id `
  * Remove a comment from a photo

### Tags 
* `GET /api/tags `
  * Retrieve index of tags 
* `POST /api/photos/:tag_id/tags `
  * Create a tag on a photo
* `GET /api/tags/:tag_id `
  * Show tag information after user clicks on single tag 
* `DELETE /api/:tag_id `
  * Remove tag from a photo 




