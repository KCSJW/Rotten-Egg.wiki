## Frontend routes

* `/` : home page
* `/movie` : movies index
* `/movie/:movieId` : movie show
* `/movie/:movieId/reviews` : movie reviews show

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

* Join Table
  * only POST and DELETE