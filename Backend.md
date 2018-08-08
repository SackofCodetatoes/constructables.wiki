# HTML
* `GET /StaticPagesController#root`

# API Endpoints
## `users`
* `GET /api/users` gets user informatin 
* `POST /api/users` creates a new user(signup)

## `session`
* `POST /api/session` logs in user 
* `DELETE /api/session` logs out user

## `projects`
* `GET /api/projects` returns list of all projects 
* `GET /api/id/projects/:id` returns specific project by id 
* `DELETE /api/projects/:id` removes a specific project
* `POST /api/projects` creates a new project
* `PATCH /api/projects/:id` Updates the project

## `comments`
* `GET /api/comments` returns list of comments on project 
* `DELETE /api/comment/:id` removes a specific comment from project
* `POST /api/comments` creates a new project comment
* `PATCH /api/comment/:id` Updates the project comment



