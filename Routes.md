# Routes

## Frontend Routes
  + ` / ` ---> main page
  + ` /plays ` ---> plays page
  + ` /musicals ` ---> musicals page
  + ` /show/:showId ` ---> shows page
  + ` /show/:showId/critic_reviews ` ---> Index of critic_reviews for show
  + ` /show/:showId/user_reviews ` ---> Index of users_reviews for show

## API Endpoints
  + ### Users
    + `POST /api/users`  ---> Sign up

  + ### Shows
    + `GET /api/shows`  ---> Returns shows filtered by type
    + `GET /api/shows/:id`  ---> Returns show

  + ### UserReviews
    + `POST /api/user_reviews`  ---> Create user_review
    + `PATCH /api/user_reviews/:id`  ---> Edit user_review
    + `DELETE /api/user_reviews/:id`  ---> Delete user_review

  + ### UserShowsToSee
    + `POST /api/user_shows_to_see`  ---> Add show to Users list
    + `DELETE /api/user_shows_to_see`  ---> Remove show from Users list