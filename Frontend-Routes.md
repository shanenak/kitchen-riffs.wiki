# Frontend Routes
* `/` and `/search/<ingredient or name>`
  * `RecipeIndex`
    * `RecipeIndexItem`
* `/recipes/:recipeId`
  * `RecipeShow`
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
* `/savedrecipes/:savedRecipeId`
  * `SavedRecipeShow`
* `/savedrecipes/:savedRecipeId/edit`
  * `SavedRecipeForm`