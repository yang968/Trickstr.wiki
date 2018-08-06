## HTML
* GET / StaticPagesController#root

## API Endpoints
### `users`
* GET /api/users - returns the user information of displayed posts and for users's followee/followed feature
* POST /api/users - sign up

### `session`
* POST /api/session - log in
* DELETE /api/session - log out

### `posts`
* GET /api/posts - returns filtered posts using data/params (Used for feed and user blog page)
* GET /api/posts/:id - returns post
* POST /api/posts - creates a post
* PATCH /api/posts/:id - edit a post
* DELETE /api/posts/:id - remove a post

### `likes`
* POST /api/posts/:post_id/likes - like post
* DELETE /api/posts/:post_id/likes - unlike post

### `follows`
* POST /api/users/:user_id/follows - follow a user
* DELETE /api/users/:user_id/follows - unfollow post

### `reblog`
* POST /api/reblogs - creates a reblog
* PATCH /api/reblogs/:id - edit a post
* DELETE /api/reblogs/:id - remove a post