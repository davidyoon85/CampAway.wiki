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

* GET /api/listings - index listings
* GET /api/listings/:id - show listing

### Reviews:

* POST /api/review - create review
* PATCH /api/reviews/:reviewId - edit review
* DELETE /api/reviews/:reviewId - delete review