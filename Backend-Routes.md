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
- `POST /api/listings/:listing_id/bookings` - make a booking from the listing page
- `GET /api/users/:user_id/bookings` - show users bookings
- `PATCH /api/users/:user_id/bookings/:booking_id:` - update booking
- `DELETE /api/bookings/:id` - cancel bookings

##

### `reviews`
- `POST /api/bookings/:booking_id/reviews` - users create review from past bookings 
- `GET /api/listings/:listing_id/reviews` - shows all reviews for that listing
- `PATCH /api/users/:user_id/reviews/:id` - edit reviews on users page
- `DELETE /api/reviews/:id` 