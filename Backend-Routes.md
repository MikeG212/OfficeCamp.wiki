# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
## `users`
* `GET /api/users - returns all users
* `GET /api/users/:id` - returns a specific user's information
* `POST /api/users` - signs up a new user
* `PATCH /api/users` - edits a user's information

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `posts`
* `GET /api/posts` - shows all posts
* `GET /api/posts/:id` - returns a specific post's information
* `POST /api/posts` - creates a new post

## `likes`
* `POST /api/likes/:id` - likes a post
* `DELETE /api/likes/:id` - removes a like from the post

## `comments`
* `POST /api/comments/:id` - creates a comment
* `DELETE /api/comments/:id` - removes a comment