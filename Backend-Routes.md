Backend Routes

## HTML

* ```GET``` ```/ StaticPagesController#root```

## API Endpoints

### ```USERS```
   * ```POST /api/users``` - Create new user (Sign Up)
   * ```GET /api/users/:id``` - Get user's information to use with "User's trips" and "User's properties" feature.
 
### ```SESSION```
   * ```POST /api/session``` - Log In
   * ```DELETE /api/session``` - Log Out

### ```PROPERTIES```
   * ```GET /api/properties``` - returns relevant properties(filtered by data/params)
   * ```GET /api/properties/:id``` - returns property
   * ```POST /api/properties``` - creates a property
   * ```PATCH /api/properties/:id``` - edits a property
   * ```DELETE /api/properties/:id``` - delists a property

### ```BOOKINGS```
   * ```GET /api/bookings``` - returns relevant bookings(filtered by user)
   * ```POST /api/properties/:id/bookings``` - books a property
   * ```PATCH /api/bookings/:id/``` - edits a booking
   * ```DELETE /api/bookings/:id``` - cancel a booking

### ```REVIEWS```
   * ```GET /api/reviews``` - returns relevant reviews(filtered by property)
   * ```POST /api/properties/:id/reviews``` - post a review for a property
   * ```PATCH /api/properties/:id/reviews``` - edits a review
   * ```DELETE /api/properties/:id/reviews``` - delete a review

