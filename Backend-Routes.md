# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
## `users`
* `GET /api/users/:id` - returns current user's homepage
* `POST /api/users` - signs up a new user

## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## teams
* `GET /api/teams` - shows all the teams
* `GET /api/teams/:id` - shows all the members of a specific team

## lists
* `GET /api/lists` - shows all of a user's lists and associated tasks
* `GET /api/lists/:id` - shows specific list and associated tasks

## tasks (POST nested under lists)
* `POST /api/lists/:listId/tasks` - create a new task

* `GET /api/tasks/:id` - shows a specific task
* `PATCH /api/tasks/:id` - update a task
* `DELETE /api/tasks/:id` -deletes a task

## projects
* `GET /api/projects/:userId/` - shows all of a user's projects
* `GET /api/projects/:userId/:id` - shows one of a user's projects

## events
* `POST /api/events` - create a new event
* `GET /api/events` - shows all events
* `GET /api/events/:id` - shows a specific event
* `PATCH /api/events/:id` - update a task
* `DELETE /api/events/:id` -deletes a task

## messages
* `POST /api/messages` - create a new message
* `GET /api/messages` - shows all messages
* `GET /api/messages/:id` - shows a specific message
* `PATCH /api/messages/:id` - update a message
* `DELETE /api/messages/:id` -deletes a message and all associated comments

## comments (POST nested under messages)
* `POST /api/message/:message_id/comments` - create a new comment
* `GET /api/comments` - shows all events
* `GET /api/comments/:id` - shows a specific event
* `PATCH /api/comments/:id` - update a task
* `DELETE /api/comments/:id` -deletes a task