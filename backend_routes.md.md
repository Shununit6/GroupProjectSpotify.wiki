# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* `GET /api/session`

### Log In a User

Logs in a current user with valid credentials and returns the current user's Information.

* `POST /api/session`

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* `POST /api/users`

## SONGS

### Get all Songs

Returns all the songs.
* Require Authentication: false
* `GET /api/songs`

### Get all Songs created by the Current User

Returns all the songs that are created by the Current User.
* Require Authentication: true
* `GET /api/songs/current`
### Get details of a Song from an id

Returns the details of a song specified by its id.

* Require Authentication: false
  * `GET /api/songs/:songId`

### Create a Song

Creates and returns a new song.

* Require Authentication: true
* `POST /api/songs`

### Add an Image to a Song based on the Song's id

Create and return a new image for a song specified by id.

* Require Authentication: true
* Require proper authorization: Current User must be the creater for the song
 * `POST /api/songs/:songId/images`

### Edit a Song

Updates and returns an existing song.

* Require Authentication: true
* Require proper authorization: Song must be created by the current user
* `PUT /api/songs/:songId`

### Delete a Song

Deletes an existing song: A logged in user may delete one of their own Songs, removing it from the list of visible Songs without causing a refresh/redirect.

* Require Authentication: true
* Require proper authorization: Song must be created by the current user
  * `DELETE /api/songs/:id`

## ALBUMS

### Get all Albums

Returns all the albums.
* Require Authentication: false
* `GET /api/albums`

### Get all Albums created by the Current User

Returns all the albums that are created by the Current User.
* Require Authentication: true
* `GET /api/albums/current`
### Get details of an album from an id

Returns the details of an album specified by its id.

* Require Authentication: false
  * `GET /api/albums/:albumId`

### Create an album

Creates and returns a new album.

* Require Authentication: true
* `POST /api/albums`

### Add an Image to an Album based on the Album's id

Create and return a new image for an album specified by id.

* Require Authentication: true
* Require proper authorization: Current User must be the creater for the album
 * `POST /api/albums/:albumId/images`

### Edit an Album 

Updates and returns an existing album.

* Require Authentication: true
* Require proper authorization: Album must be created by the current user
* `PUT /api/albums/:albumId`

### Delete an album 

Deletes an existing album: A logged in user may delete one of their own Albums, removing it from the list of visible Albums without causing a refresh/redirect.

* Require Authentication: true
* Require proper authorization: Album must be created by the current user
  * `DELETE /api/albums/:id`

## LIKES
### Get all Likes
Returns all the likes of a song.
* Require Authentication: false
* `GET /api/songs/:id/likes`

### Like or unlike a song
* A logged in user can like or unlike a song with visible confirmation without causing a refresh/redirect.
  
  * `POST /api/songs/:id/likes`
  * `DELETE /api/songs/:id/likes`

## PLAYLISTS

### Get all Playlists

Returns all the playlists.
* Require Authentication: false
* `GET /api/playlists`

### Get all Playlists created by the Current User

Returns all the playlists that are created by the Current User.
* Require Authentication: true
* `GET /api/playlists/current`

### Add a song to one of the current user’s playlists

Create and return a new song for a playlist specified by id.

* Require Authentication: true
* Require proper authorization: Current User must be the creater for the playlist
 * `POST /api/playlists/:playlistId/songs`

