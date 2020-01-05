## Frontend routes

* `/` : home page
* `/movie` : movies index page
* `/movie/:movieId` : movie show page
* `/movie/:movieId/reviews` : movie reviews show page

## Backend routes

* User
  * `POST /api/users` : sign up

* Movies
  * `GET /api/movies` : movies index
  * `GET /api/movies/:id` : movie show

* Reviews
  * `POST /api/review` : create a review
  * `PATCH /api/reviews/:id` : edit a review
  * `DELETE /api/reviews/:id` : delete a review