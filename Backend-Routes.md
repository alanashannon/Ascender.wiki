# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns the user information of displayed projects
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out

### `projects`
* `GET /api/projects` - returns relevant projects
* `GET /api/projects/:id` - returns a project
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - delete a project

### `categories`
* `GET /api/categories` - returns list of categories

### `rewards`
* `GET /api/projects/rewards/:id` - returns a project's rewards

### `backings`
* `GET /api/projects/backings/:id` - returns a project's backings