# HTML
* `GET / StaticPagesController#root`

# API Endpoints
## `users`
* `GET / api/members` gets user informatin 
* `POST / api/members` creates a new user/signup

## `session`
* `POST / api/session` logs in user 
* `DELETE / api/session` logs out user

## `projects`
* `GET / api/howto` returns list of all projects 
* `GET / api/id/:project_name` returns a project of project name 
* `DELETE / api/id/:project_name` removes a specific project
* `POST / api/id/:project_name` creates a new project
* `PATCH / api/id/:project_name` Updates the project

## `comments`
* `GET / api/id/:project_name/comments` returns list of comments on project 
* `DELETE / api/id/:project_name/comment/:id` removes a specific comment from project
* `POST / api/id/:project_name` creates a new project comment
* `PATCH / api/id/:project_name/comment/:id` Updates the project comment



