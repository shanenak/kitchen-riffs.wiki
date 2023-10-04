## Frontend Routes
* `/` and `/search/<ingredient or name>`
  * `RecipeIndex`
    * `RecipeIndexItem`
* `/recipes/:recipeId`
  * `RecipeIndexItem`
  * `RatingForm` if logged in
  * `SavedRecipeForm` if logged in
* `/login`
  * `SessionForm`
* `/signup`
  * `UserForm`
* `/ratings/:ratingId/edit`
  * `RatingForm`
* `/users/:userId`
  * `SavedRecipeIndex`
    * `SavedRecipeIndexItem`
* `/savedrecipes/:SavedRecipeId`
  * `SavedRecipeIndexItem`

* `/savedrecipes/:SavedRecipeId/edit`
  * `SavedRecipeForm`