##  HTML
  * `GET` / `StaticPagesController#root`

##  API Endpoints
  ### `users`
  * `POST /api/users` - sign up
  * `GET /api/users` - returns the user information of displayed pins and boards and for the User Search feature

  ### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out

  ### `pins` 
  * `POST /api/pins` - user can create a pin
  * `GET/api/pins` - return all pins
  * `GET /api/pins/:id` - returns a pin
  * `DELETE /api/pins` - user can delete a pin

  ### `boards` 
  * `POST /api/boards` - user can create boards
  * `GET /api/boards/:id` - returns a board
  * `GET /api/users/:user_id/boards` - return a user's all boards
  * `DELETE /api/boards` - user can create boards

  ### `follows` 
  * `POST /api/users/:user_id/follows` - follow a user
  * `DELETE /api/users/:user_id/follow` - unfollow a user