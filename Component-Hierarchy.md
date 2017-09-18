## Functional Component Hierarchy
  
* `Root`
    * `App`
        * `NavBar`
        * `MainPage`
        * `Footer`
## NavBar
  
* `NavBar`
    * `SessionButtonsContainer` + `SessionButtons`
        * State: `session`
## Cities
  
* `CityIndexContainer` + `CityIndex`
    * Route: `/cities/index`
    * State: `cities`, `users`
    * Components:
        * `CityIndexItem`
            * State: `cities[:id]`, `ui`
* `UserCityContainer` + `CityIndex`
    * Route: `cities/:id`
    * State: `cities`, `users`
    * Components:
        * `CityIndexItem`
            * State: `cities[:id]`, `users[:id]`, `ui`
## Events
  
* `EventIndexContainer` + `EventIndex`
    * Route: `events/index`
    * State: `events`, `cities`, `users`
    * Components:
        * `EventIndexItem`
            * State: `events[:id]`, `cities[:id]`, `users[:id]`, `ui`
* `EventShowContainer` + `EventShow`
    * Route: `/events/:eventID`
    * State: `events[:id]`, `cities[:id]`, `users[:id]`, `ui`
* `EventFormContainer` + `EventForm`
    * Route: `/events/new`
    * State: `events[:id]`, `cities[:id]`, `users[:id]`, `ui`
## Users
  
* `UserProfileContainer` + `EventIndex`
    * Route: `/users/:userID`
    * State: `users`, `events`
    * Components
        * `EventIndexItem`
            * State: `users[:id]`, `events[:id]`
