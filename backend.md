# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns user information of displayed activities
* `POST /api/users`- signup

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `routes`
* `GET /api/routes` - returns all routes
* `GET /api/routes/:id` ` returns a route
* `POST /api/routes` - creates a route
* `PATCH /api/routes` - edit an existing route
* `DELETE /api/routes` - remove an existing route

### `activities`
* `GET /api/activities` - returns all activities
* `GET /api/activities/:id` - returns an activity
* `POST /api/activities` - creates an activities
* `PATCH /api/activities` - edits an existing activity
* `DELETE /api/activities` - removes an existing activity

### `comments`
* `POST /api/comments` - creates a new comment
* `PATCH /api/comments` - edits an existing comment 
* `DELETE /api/comments` - deletes a comment

### `kudos`
* `POST /api/kudos` - creates a kudo
* `DELETE /api/kudos` - deletes a kudo



