# Backend Routes

## HTML

`GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### users
* `GET /api/users` - returns the user information
* `POST /api/users` - sign up new user

### session
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### recipes
* `GET /api/recipes` - returns all recipes
* `GET /api/recipes/:id` - returns recipe

### saved_recipes
* `GET /api/users/:id/saved_recipes` - returns recipes saved by current user
* `GET /api/users/:id/saved_recipes/:id` - returns saved recipe with notes
* `POST /api/users/:id/saved_recipes` - saves a recipe with notes
* `PATCH /api/saved_recipes/:id` - edit notes in recipe
* `DELETE /api/saved_recipes/:id` - remove a saved recipe

### ratings
* `GET /api/recipes/:id/ratings` - returns all ratings for specified recipe
* `GET /api/ratings/:id` - returns saved rating and comment
* `POST /api/recipes/:id/ratings` - saves a rating for the specified recipe and optionally comment
* `PATCH /api/ratings/:id` - edits a rating and optionally comment
* `DELETE /api/ratings/:id` - removes a rating and optionally comment