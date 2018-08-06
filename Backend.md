# HTML
* `GET / StaticPagesController#root`

#API Endpoints
## `users`
* `GET / api/users` gets user informatin 
* `POST / api/users` creates a new user/signup

## `session`
* `POST / api/session` logs in user 
* `DELETE / api/session` logs out user

## `projects`
* `GET / api/projects` returns list of all projects 
* `GET / api/project/:id` returns a project of :id 
* `DELETE / api/project/:id` removes a specific project
* `POST / api/project/:id` creates a new project
* `PATCH / api/project/:id` Updates the project

## `comments`
* `GET / api/project/:id/comments` returns list of comments on project 
* `DELETE / api/project/:id/comment/:id` removes a specific comment from project
* `POST / api/project/:id` creates a new project comment
* `PATCH / api/project/:id/comment/:id` Updates the project comment



