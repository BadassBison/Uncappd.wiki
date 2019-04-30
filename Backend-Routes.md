# Backend Routes

## HTML

* `GET /` StaticPagesController#root

## API Endpoints
### `Users`
* `GET /api/users` - Returns information for search feature
* `POST /api/users` - Sign up

### `Session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `Beers`
* `GET /api/beers` - Returns beers
* `GET /api/beers/:beerName` - Returns a specific beer
* `POST /api/beers` - Creates a new beer
* `PATCH /api/beers/:beerName` - Edit a beer

### `Breweries`
* `GET /api/breweries` - Returns breweries
* `GET /api/breweries/:beerName` - Returns a specific brewery
* `POST /api/breweries` - Creates a new brewery
* `PATCH /api/breweries/:beerName` - Edit a brewery

### `Venues`
* `GET /api/venues` - Returns venues
* `GET /api/venues/:beerName` - Returns a specific venue
* `POST /api/venues` - Creates a new venue
* `PATCH /api/venues/:beerName` - Edit a venue

### `Badges`
* `GET /api/badges` - Returns badges
* `GET /api/badges/:badge` - Returns a specific badge

### `Friends`
* `GET /api/friends` - Returns friends
* `GET /api/friends/:username` - Returns a specific friend
* `POST /api/friends` - Creates a new friendship
* `DELETE /api/friends/:username` - Ends a friendship

### `Friend Requests`
* `GET /api/friendRequests` - Returns friend requests
* `GET /api/friendRequests/:username` - Returns a specific friend requests
* `POST /api/friendsRequests` - Creates a new friend request
* `DELETE /api/friendsRequests/:username` - Ends a friend request