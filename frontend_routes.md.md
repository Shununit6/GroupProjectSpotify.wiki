# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/songs`

This page displays all Songs and their Likes, as well as a navigation bar with login/signup or logout buttons.  Each Song has an update and delete button _if it belongs to the currently logged in user_.  Logged in users can Like Songs on this page.

* `GET /songs`
* `PUT /songs/:id`
* `DELETE /songs/:id`
* `POST /songs/:id/likes`
* `DELETE /songs/:id/likes`

## `/songs`

This page displays a form with which a logged in user can create a new Song, as well as a navigation bar with a logout button.

* `POST /songs`

## `/songs/:id`

This page displays individual Songs with associated Likes, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the Song, this page also displays an update and delete button.  Logged in users can Like the Song.  The logged in owners of those Likes can delete them (unlike).

* `GET /songs/:id`
* `PUT /songs/:id`
* `DELETE /songs/:id`
* `POST /songs/:id/likes`
* `DELETE /songs/:id/likes`

## `/users/:id/songs`

This page displays all Songs logged in user owns with update and delete button, as well as a navigation bar with a logout button.

* `GET /users/:id/songs`
* `PUT /songs/:id`
* `DELETE /songs/:id`

## `/albums`

This page displays all Albums, as well as a navigation bar with login/signup or logout buttons.  Each Album has an update and delete button _if it belongs to the currently logged in user_.

* `GET /albums`
* `PUT /albums/:id`
* `DELETE /albums/:id`

## `/albums`

This page displays a form with which a logged in user can create a new Album, as well as a navigation bar with a logout button.

* `POST /albums`

## `/albums/:id`

This page displays individual Albums with associated Songs and their Likes, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the Album, this page also displays an update and delete button.

* `GET /albums/:id`
* `PUT /albums/:id`
* `DELETE /albums/:id`


## `/users/:id/albums`

This page displays all Albums logged in user owns with update and delete button, as well as a navigation bar with a logout button.

* `GET /users/:id/albums`
* `PUT /albums/:id`
* `DELETE /albums/:id`

## `/playlists`

This page displays all Playlists, as well as a navigation bar with login/signup or logout buttons.  Each Playlist has an update and delete button _if it belongs to the currently logged in user_.

* `GET /playlists`
* `PUT /playlists/:id`
* `DELETE /playlists/:id`

## `/playlists`

This page displays a form with which a logged in user can create a new Playlist, as well as a navigation bar with a logout button.

* `POST /playlists`

## `/playlists/:id`

This page displays individual Playlists with associated Songs and their Likes, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the Playlist, this page also displays an update and delete button.

* `GET /playlists/:id`
* `PUT /playlists/:id`
* `DELETE /playlists/:id`

## `/users/:id/playlists`

This page displays all Playlists logged in user owns with update and delete button, as well as a navigation bar with a logout button.

* `GET /users/:id/playlists`
* `PUT /playlists/:id`
* `DELETE /playlists/:id`