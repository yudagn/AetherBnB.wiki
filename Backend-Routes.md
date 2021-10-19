# Backend Routes
## HTML 
 - `GET /` `StaticPagesCotroller#root`

## API Endpoints

### `users`
- `GET /api/users/:id` - returns details of a single user, their reservations, and their owned listings, and the reviews they've left
- `POST /api/users` - sign up a new user 
- `PATCH /api/users/:id` - edit a user only when id is current user
- `DELETE /api/users/:id` - deletes account

##

### `session`
- `POST /api/session` - sign user in
- `DELETE api/session` - log out user

##

### `listings`
- `GET /api/listings` - custom route returns listings filtered by search
- `GET /api/listings/:id` - returns listing
- `POST /api/listings` - create a listing
- `PATCH /api/listings/:id` - edit a listing
- `DELETE /api/listings/:id` - delete a listing

##

### `bookings`
- `POST /api/bookings` - make a booking from the listing page
- `GET /api/bookings` - show users bookings
- `GET /ap[i/booking/:id` - show individual booking
- `DELETE /api/bookings/:id` - cancel bookings

##

### `reviews`
- `POST /api/reviews` - users create review from past bookings 
- `GET /api/reviews` - shows all reviews for that listing
- `DELETE /api/reviews/:id` 