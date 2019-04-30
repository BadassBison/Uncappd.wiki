# Frontend Routes and Components

### `Root`

* App
    * NavBar
    * (Main app components)
    * Footer

***

## Main App components

`/` (user not logged in)
* `splash`

`/` (user is logged in)
* redirect to `/home`

`/login`
* Log in form (modal appearance)

`/signup`
* Signup form (modal appearance)

`/home` 
* Personal page
    * Posts index
    * Personal info box
    * Lists

`/user`
* redirect to `/home`

`/user/:username`
* User profile page
    * User Header
         * Personal info layout
    * Image bar
    * Posts index
    * Lists
    * Badges
    * Top Beers
    * Top Venues

`/beer`
* redirect to `/home`

`/beer/:beerName`
* Beer profile page
    * Beer Header
    * Image bar
    * Posts index

`/brewery`
* redirect to `/home`

`/brewery/:breweryName`
* Brewery profile page
    * Brewery Header
    * Image bar
    * Posts index
    
`/venue`
* redirect to `/home`

`/venue/:venueName`
* Venue profile page
    * Venue Header
    * Images
    * Posts index