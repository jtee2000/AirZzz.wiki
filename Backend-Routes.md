# HTML 
   * `GET /` `StaticPagesController#root`
# API Endpoints
##  ` users `
   * `GET /api/users` - gets user information 
   * `POST /API/USERS`  - sign up an individual user 
##  `session` 
   * `POST /api/session` - log in a user 
   * `DELETE /api/session` - log out a user 
## `listings`
   * `GET /api/listings` - should return all relevant listings based on what the user searched 
   * `GET /api/listing/:id` - returns the information for a single listing 
   * `POST /api/listings` - creates a listing 
   * `PATCH /api/listing/:id` - updates a listing 
   * `DELETE /api/listing/:id` - deletes a listing 
## Reviews 
   * `GET /api/listings/reviews` - shows all the reviews for a particular listing 
   * `POST /api/listings/review/:id` - creates one particular review 
   * `PATCH /api/listings/review/:id` - edits one review 
   * `DELETE /api/listings/review/:id` - deletes one review 
## Rentals 
   * `GET /api/listings/rentals` - shows all upcoming rentals 
   * `POST /api/listings/rental/:id` - create a rental request 
   * `PATCH /api/listings/rental/:id` - edit a rental request 
   * `DESTROY /api/listings/rental/:id` - delete a rental request 

   
   
