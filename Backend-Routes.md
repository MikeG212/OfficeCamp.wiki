# HTML
* GET/ StaticPagesController#root

# API Endpoints
## users
* GET /api/users/:id - returns current user's homepage
* POST /api/users - signs up a new user
## session
* POST /api/session - log in
* DELETE /api/session - log out
## teams
* GET /api/teams/ - shows all the teams
* GET /api/teams/:id - shows all the members of a specific team

## lists
* GET /api/lists/:userId - shows all of a user's lists and associated tasks

## tasks (nested under lists)
* PATCH /api/lists/:listId/tasks - update
* POST /api/lists/:listId/tasks - create a new task
* PATCH /api/lists/:listId/tasks - update a task
* DELETE /api/lists/:listId/tasks/:id -deletes a task (marks it complete

## projects
* GET /api/projects/:userId/- shows all of a user's projects
* GET /api/projects/:userId/:id - shows one of a user's projects

## events
