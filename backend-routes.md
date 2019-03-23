# Backend Routes

## HTML

GET / StaticPagesController#root

## API Endpoints

### Users:

* POST /api/users - sign up

### Session:

* POST /api/session - login
* DELETE /api/session - logout

### Listings:

* GET /api/listings - returns relevant listings
* GET /api/listings/:id - returns a listing
* POST /api/listings/:id/bookings - create a booking

### Reviews:

* POST /api/review - creates a review
* GET /api/reviews/:reviewId - returns a review
* PATCH /api/reviews/:reviewId - edit a review
* DELETE /api/reviews/:reviewId - delete a review