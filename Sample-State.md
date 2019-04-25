```javascript
{
    entities: { 
        users: {
            
        },
        reviews: {},
        beers: {},
        breweries: {},
        venues: {},
        badges: {},
        friends: {},
        friendRequests: {},
        wishlist: {},
        favoriteBreweries: {},
        userBadges: {}
     },
    ui: { 
        loading: true/false 
    },
    errors: {
        signup: ["Must fill in all required fields"],
        login: ["Incorrect username/password combination"],
        beerExists: ["Can only add beers that do not exist"],
        breweryExists: ["Can only add breweries that do not exist"],
        venueExists: ["Can only add venues that do not exist"]
    },
    session: {
        currentUserId: 3
    }
 }
```