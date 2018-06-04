## Frontend Routes
* `/login`
* `/signup`
* `/stream`
* `/users/:userId`
* `/tracks/:trackId`
* `/tracks/new`
* `/tracks/:trackId/edit`

## API Endpoints
## `users`
* GET `/api/users` - get all users
* POST `/api/users` - new user
## `tracks`
* GET `/api/:user_id/tracks` - returns all tracks for a user
* POST `/api/tracks`- creates track
* PATCH `/api/tracks/:track_id` - edit track
* DELETE `/api/tracks/:track_id` - destroy track
## `comments`
* POST `/api/comments` - add comment
* DELETE `/api/comments/:comment_id` - destroy comment
## `session`
* POST `/api/session/` - Log user in.
* DELETE `/api/session/` - Log user out.
## `search`
* GET `/api/search/?term=<term_to_search>` - get search results