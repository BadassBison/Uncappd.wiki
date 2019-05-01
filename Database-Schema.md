# Database Schema
## `users`
Column Name | Date Type | Content
------------|-----------|--------
`id` | integer | primary key, auto increment
`username` | string | not null
`email` | string | not null
`password_digest` | string | not null
`session_token` | string | not null
`first_name` | string 
`last_name` | string
`location` | string
`gender` | string
`country` | string
`birthday` | string
* index: username, unique
* index: email, unique 
***

## `Reviews/Posts`
Column Name | Date Type | Content
------------|-----------|--------
`id` | integer | primary key, auto increment
`user_id` | integer | not null
`beer_id` | integer | not null
`venue_id` | integer | not null
`content` | text 
`photo_id` | integer
`rating` | integer
* index: `user_id`
* index: `beer_id`
* index: `venue_id`
* Foreign Key: `user_id` belongs to users
* Foreign Key: `beer_id` belongs to beers
* Foreign Key: `venue_id` belongs to venues
***

## `Beers`
Column Name | Date Type | Content
------------|-----------|--------
`id` | integer | primary key, auto increment
`name` | string | not null
`beerType` | string | not null
`rating` | float | not null
`brewery_id` | integer | not null
* index: name, unique
* index: `brewery_id`
* Foreign Key: `brewery_id` belongs to breweries
***

## `Breweries`
Column Name | Date Type | Content
------------|-----------|--------
`id` | integer | primary key, auto increment
`name` | string | not null
`location` | string | not null
`category` | string | not null
* index: name, unique
***

## `Venues`
Column Name | Date Type | Content
------------|-----------|--------
`id` | integer | primary key, auto increment
`name` | string | not null
`location` | string | not null
`category` | string | not null
* index: name, unique
***

## `BeersOfVenue`
Column Name | Date Type | Content
------------|-----------|--------
`id` | integer | primary key, auto increment
`beer_id` | integer | not null
`venue_id` | integer | not null
* index: `beer_id`
* index: `venue_id`
* Foreign Key: `beer_id` belongs to beers
* Foreign Key: `venue_id` belongs to venues
***

## `Badges`
Column Name | Date Type | Content
------------|-----------|--------
`id` | integer | primary key, auto increment
`name` | string | not null
`content` | text | not null
* index: name, unique
***

## `Friends`
Column Name | Date Type | Content
------------|-----------|--------
`id` | integer | primary key, auto increment
`friender_id` | integer | not null
`friended_id` | integer | not null
* index: `friender_id`
* index: `friended_id`
* Foreign Key: `friender_id` belongs to users
* Foreign Key: `friended_id` belongs to users
***

## `Friend Requests`
Column Name | Date Type | Content
------------|-----------|--------
`id` | integer | primary key, auto increment
`requestor_id` | integer | not null
`receiver_id` | integer | not null
* index: `requestor_id`
* index: `receiver_id`
* Foreign Key: `requestor_id` belongs to users
* Foreign Key: `receiver_id` belongs to users
***

## `Favorite Breweries`
Column Name | Date Type | Content
------------|-----------|--------
`id` | integer | primary key, auto increment
`user_id` | integer | not null
`brewery_id` | integer | not null
* index: `user_id`
* Foreign Key: `user_id` belongs to users
* Foreign Key: `brewery_id` belongs to breweries
***

## `User Badges`
Column Name | Date Type | Content
------------|-----------|--------
`id` | integer | primary key, auto increment
`user_id` | integer | not null
`badge_id` | integer | not null
* index: `user_id`
* Foreign Key: `user_id` belongs to users
* Foreign Key: `badge_id` belongs to badges
***
