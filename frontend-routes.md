# Frontend Routes

The structure of our components:

* `Root` 
  * `App`
    * NavBar
    * (main component)

The following are routes of main components within `App`; these will render under our `NavBar`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/recipes`
  * `RecipeIndex`
    * `RecipeIndexItem`
* `/recipes/:recipeId`
  * `RecipeIndexItem`
* `/recipes/comments/:commentId/new`
  * CommentForm
* `/recipes/comments/:commentId/edit`
  * CommentForm
