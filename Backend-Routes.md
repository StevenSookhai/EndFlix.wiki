# HTML

- `GET / StaticPagesController#root`
# API Endpoints

### `session`

- `POST /api/session` - sign in a user
- `DELETE /api/session` - sign out a user

### `users`
- `POST /api/users` - creates a new user account, returns that user's information
- `GET /api/users/:id`- returns information about a particular user
- `DELETE /api/users/:id` - deletes a user's account

### `profiles`

- `GET /api/users/:id/profiles` - returns all profiles for the current user
- `POST /api/users/:id/profiles` - creates a profile for the current user
- `PATCH /api/profiles/:id` - edit a profile information
- `GET /api/profiles/:id` - returns a profile
- `DELETE /api/profiles/:id` - delete a particular profile

### `mylist`

- `POST /api/my-list/` - add a movie to a mylist
- `DELETE /api/my-list/:id` - remove a movie from a mylist

### `movies`

- `GET /api/movies/` - returns a list of movies to be displayed on homepage
- `GET /api/movies/:id` - returns a particular movie information


### `genres`

- `GET /api/genres` - returns all available genres available 
- `GET /api/genres/:id` - returns a single genre