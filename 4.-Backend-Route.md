## HTML 
   * `GET / StaticPagesController#root` 

## API Endpoints 
   * `users` 
      * `POST /api/users` - Sign up 
      * `GET /api/users/:id`- User's Profile 
      * `GET /api/users/:user_id/users` - User's Friends Page
   * `session` 
      * `POST /api/session` - Log in 
      * `DELETE /api/session` - Log out 
   * `friend_requests` 
      * `POST /api/friend_requests/:requester_id/:requestee_id` - send a friend request 
      * `DELETE /api/friend_requests/:requester_id/:requestee_id` - accept or cancel a friend request  	
   * `friends` 
      * `POST /api/friends/:user_first_id/:user_second_id` - friends another user 
      * `DELETE /api/friends/:user_first_id/:user_second_id` - unfriends another user 	
   * `posts`
      * `GET /api/posts` - return relevant posts (filter by `params`) 
      * `GET /api/posts/:id` - return a specific post 
      * `POST /api/posts` - create a new post 
      * `PATCH /api/posts/:id`- edit a post 
   * `comments` 
      * `GET /api/posts/:post_id/comments` - return comments of a specific post 
      * `POST /api/posts/:post_id/comments` - create a new comment 
      * `PATCH /api/posts/:post_id/comments` - edit a comment 