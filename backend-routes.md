# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user information, follows, pins and boards
+ `POST /api/users` - sign up
+ `POST /api/setting` - edit current user profile(bonus)

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `pins`
+ `GET /api/pins/:id` - returns pin
+ `POST /api/pins` - creates a pin
+ `PATCH /api/pins/:id` - edit a pin
+ `DELETE /api/pins/:id` - remove a pin

### `boards`
+ `GET /api/boards/:id` - returns board
+ `POST /api/boards` - creates a board
+ `PATCH /api/boards/:id` - edit a board
+ `DELETE /api/boards/:id` - remove a board	

### `follows`
+ `POST /api/follows` - create follow
+ `DELETE /api/follows/:id` - unfollow(delete the follow)
