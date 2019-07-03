## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - Returns the user's information
* `POST /api/users` - Sign up
### `events`
* `GET /api/events` - Returns all events
* `GET /api/events/:id` - Returns a particular event's information
* `GET /api/teams/:team_id/events` - Returns all events involving a particular team
* `GET /api/venues/:venue_id/events` - Returns all events involving a particular venue
### `teams`
* `GET /api/teams` - Returns all teams
* `GET /api/teams/:id` - Returns a particular team's information
### `tickets`
* `PATCH /api/tickets/:ticket_id` - Returns a particular ticket's information
### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out