Frontend Routes

* Root
  * App
    * NavBar
       * SearchBar
       * NavigationButtons
    * (Main component)
    * Footer
 
The following routes, defined in App, will render components between NavBar and Footer.

* **```/```** - Homepage
  * ```Splash```

* **```/login```** - Log In Form
  * ```Session Form```

* **```/signup```** - Sign Up Form
  * ```Session Form```

* **```/properties```** - List of all properties
  * ```PropertiesIndex```
    * PropertiesIndexItem

* **```/properties/new```** - List your property
  * ```ListPropertyForm```
    * PropertiesIndexItem

* **```/properties/:propertyId```** - Property Show Page
  * ```PropertyShow```
     * PhotosIndex
     * Description
     * BookingForm
     * ReviewForm
     * ReviewIndex
         * ReviewIndexItem
     * Map

* **```/users/:userId/trips```** - User's trips (bookings)
  * ```PropertiesIndex```
     * PropertiesIndexItem

* **```/users/:userId/trips/:tripId/edit```** - Edit a trip
  * ```EditTripForm```

* **```/users/:userId/properties```** - User's properties
  * ```PropertiesIndex```
     * PropertiesIndexItem

* **```/users/:userId/properties/:propertyId/edit```** - Edit a property
  * ```EditPropertyForm```

