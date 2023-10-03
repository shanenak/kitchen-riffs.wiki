## HTML

GET / - StaticPagesController#FrontendIndex

## API Endpoints

### users
* GET /api/users - returns the user information and the recipes that they have saved
* POST /api/users - sign up
### session
* GET /api/session - restore session
* POST /api/session - log in
* DELETE /api/session - log out
### recipes
* GET /api/recipes - returns relevant recipes (filtered by data/params)
* GET /api/recipes/:id - returns recipe
### saved_recipes
* GET /api/saved_recipes - returns relevant recipes (filtered by current user)
* GET /api/saved_recipes/:id - returns saved recipe with notes
* POST /api/saved_recipes - saves a recipe with notes
* PATCH /api/saved_recipes/:id - edit notes in recipe
* DELETE /api/saved_recipes/:id - remove a saved recipe
### ratings
* GET /api/ratings - returns relevant ratings (filtered by current recipe)
* GET /api/ratings/:id - returns saved rating and comment
* POST /api/ratings - saves a rating and optionally comment
* PATCH /api/ratings/:id - edits a rating and optionally comment
* DELETE /api/ratings/:id - removes a rating and optionally comment