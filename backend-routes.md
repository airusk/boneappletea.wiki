# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

## `users`
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - login
* `DELETE /api/session` - log out

## `recipes`
* `GET /api/recipes` - index of recipes
* `GET /api/recipes/:id` - returns a recipe

## `comments`
* `POST /api/recipes/:recipe_id/comments` - comment on a recipe
* `PATCH /api/recipes/:recipe_id/comments/:comment_id` - edit a comment on a recipe
* `DELETE /api/recipes/:recipe_id/comments/:comment_id` - delete a comment on a recipe

## `tags`
* `GET /api/tags` - returns relevant recipes (filtered by `data`/`params`)