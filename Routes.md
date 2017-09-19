## API Endpoints
  
### `users`
* `POST /api/users` - sign up
### `session`
* `POST api/session/` - log in
* `DELETE api/session/:id` - log out
### `cities`
* `INDEX api/cities` - shows all available `cities` if `user` has not selected home city
* `GET /api/cities/:id` - shows selected home city
* `POST /api/cities/` - selects `city` as home city
* `DELETE api/cities/:id` - removes `city` as `user`'s home city
### `events`
* `INDEX api/events` - shows all events for selected home city (filtered by `data`/`params`)
* `GET /api/events/{id}` shows selected event
* `POST /api/events/` - signs `user` up for selected `event`
* `GET /api/events/new` - creates a new `event` for a `user` to host
---
## Frontend Routes
  
* `/login`
* `/signup`
* `/users/:userId` - Dashboard (joined/hosted `event`s
* `/cities/cityID` - available `event`s, homepage
* `/hosting` - host an `event`