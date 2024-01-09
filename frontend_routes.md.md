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

## `/`

This page displays all Songs and their Likes, as well as a navigation bar with login/signup or logout buttons.  Each Song has an update and delete button _if it belongs to the currently logged in user_.  Logged in users can Like Songs on this page.

* `GET /`
* `POST /songs/:id/likes`
* `DELETE /songs/:id/likes`

## `/songs`

This page displays a form with which a logged in user can post a new Song, as well as a navigation bar with login/signup or logout buttons.

* `POST /songs`

## `/songs/:id`

This page displays individual Songs with associated details, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the Song, this page also displays an update and delete button.  Logged in users can Like the Song.  The logged in owners of those Likes can delete them (unlike).

* `GET /songs/:id`
* `POST /songs/:id/likes`
* `DELETE /songs/:id/likes`