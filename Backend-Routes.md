## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - Returns the users news feed
* `POST /api/users` - Sign up
* `GET /api/users/:query` - User search route
* `GET /api/user/:userId` - Show user
* `PATCH /api/users/:userId` - Update user

### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `posts`
* `GET /api/posts` - returns posts
* `GET /api/posts/:id` - returns specific post/photo/video
* `POST /api/posts` - Creates a post
* `PATCH /api/posts/:id` - Edits a post
* `DELETE /api/posts/:id` - Removes a post

### `comments` 
* `POST /api/comments` - Creates a comment
* `PATCH /api/comments/:id` - Edits a comment
* `DELETE /api/comments/:id` - Removes a comment

### `friends`
* `POST /api/friends` - Add a friend
* `DELETE /api/friends/:id` - Remove a friend

### `likes`
* `POST /api/likes` - Likes a post
* `DELETE /api/likes/:id` - Unlike a post