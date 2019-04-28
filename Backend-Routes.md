Backend Routes
======
HTML
------
* `GET /` `StaticPagesController#root`

API Endpoints
------
### `users`
* `POST /api/users` - sign up
* `GET /api/users/:id` - returns user profile page

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `beers`
* `GET /api/beers` -returns beer index
* `GET /api/beers/:id` - returns a beer
* `POST /api/beers` - creates a beer
* `PATCH /api/beers/:id` - edit a beer
* `DELETE /api/beers/:id` - remove/delete a beer

### `checkins`
* `POST /api/beers/:id/checkin` - check in a beer
 
