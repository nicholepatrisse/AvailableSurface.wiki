# HTML
* `GET /` `StaticPageController#root`

# API Endpoints (Backend)
## `users`
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

## `restaurants`
* `GET /api/restaurants` - returns relevant restaurants (filtered by data/params)
* `GET /api/restaurants/:id` - returns restaurant
* `POST /api/restaurants` - creates a restaurant
* `PATCH /api/restaurants` - edit a restaurant
* `DELETE /api/restaurants` - remove a restaurant

## `reservations`
* `GET /api/reservations` - returns relevant reservations (filtered by data/params)
* `POST /api/reservations` - create a reservation
* `PATCH /api/reservations/:id` - update a reservation
* `DELETE /api/reservations/:id` - delete a reservation 

## `ratings`
* `GET /api/ratings` - returns relevant ratings (filtered by data/params)
* `POST /api/ratings` - create a new rating/review
* `PATCH /api/ratings/:id` - update a rating/review
* `DELETE /api/ratings/:id` - remove a rating/review

## `favorites`
* `POST /api/restaurants/:id/favorites` - save a favorite
* `DELETE /api/restaurants/:id/favorites` - remove a favorite