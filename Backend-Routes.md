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

### `activities`
* `GET /api/users/:id/activities` - returns users relevant activities (filtered 
   by `data / params`)
* `GET /api/users/:id/followings/activities` -returns relevant activities for 
   user and users followings (filtered by `data / params`)
* `GET /api/activities/:id` - returns activity
* `POST /api/activities` - creates activity
* `PATCH /api/activities` - edit an activity
* `DELETE /api/activities` - remove an activity

### `comments`
* `GET /api/activities/:activities_id/comments` - returns an activities comment
* `DELETE /api/activities/:activities_id/comments` - deletes a comment

### `followers`
* `GET /api/users/:user_id/followers` - returns users followers

### `followings`
* `GET /api/users/:user_id/followings` - returns users follows
* `DELETE /api/users/:user_id/followings/:followings_id` - unfollow user

### `kudos`
* `POST /api/activities/:activities_id/kudos` - kudo an activity
* `DELETE /api/activities/:activities_id/kudos` - unkudo an activity

