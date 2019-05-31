# Backend Routes

## HTML

GET / StaticPagesController#root

## API Endpoints

### Users:

* POST /api/users - sign up

### Session:

* POST /api/session - login
* DELETE /api/session - logout

### Spots:

* GET /api/spots - index spots
* GET /api/spots/:id - show spots
* POST /api/spots - create spots
* PATCH /api/spots/:id - edit spots
* DELETE /api/spots/:id - delete spots

### Bookings:

* POST /api/spots/:spot_id/bookings - create spots
* GET /api/bookings/:id - show spots
* DELETE /api/bookings/:id - delete spots

### Reviews:

* POST /api/spots/:spot_id/reviews - create review
* PATCH /api/spots/:spot_id/reviews/:id - edit review
* DELETE /api/reviews/:id - delete review