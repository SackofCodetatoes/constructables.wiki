# HTML
* `GET /StaticPagesController#root`

# API Endpoints
## `users`
* `GET /api/users` gets user informatin 
* `POST /api/users` creates a new user/signup

## `session`
* `POST /api/session` logs in user 
* `DELETE /api/session` logs out user

## `projects`
* `GET /api/howto` returns list of all projects 
* `GET /api/id/:project_title` returns a project of project title 
* `DELETE /api/id/:project_title` removes a specific project
* `POST /api/id/:project_title` creates a new project
* `PATCH /api/id/:project_title` Updates the project

## `comments`
* `GET /api/id/:project_title/comments` returns list of comments on project 
* `DELETE /api/id/:project_title/comment/:id` removes a specific comment from project
* `POST /api/id/:project_title` creates a new project comment
* `PATCH /api/id/:project_title/comment/:id` Updates the project comment



