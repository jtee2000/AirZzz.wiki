Component organization: 
* `Root`
   * `App`
      * `NavBar` 
      * Insert main components 
      * Footer 
Navigation to the following URL will render the sub-component 
* `/`
   * Splash page 
* `/login`
   * SessionForm 
* `/signup_login`
   * SessionForm 
* `/listings/new`
   * ListingForm 
* `/listings/:id` 
   * ListingComponent
      * ListingIndex  
      * ReviewsComponent 
* `/listings/:id/amenities`
   * ListingComponent 
       * AmenitiesComponent
* `/listings`
   * ListingComponent 
   * MapComponent 
* `/trips`
   * RentalsComponent 
* `/trips/new`
   * RentalsComponent 
      * RentalForm 

 
 

