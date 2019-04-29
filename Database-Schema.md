# Database Schema
## `Users`
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
username | string | not null
email | string | not null
password_digest | string | not null
session_token | string | not null
first_name | string 
last_name | string
location | string
gender | string
country | string
birthday | string
* index: username, unique
* index: email, unique 
***

## `Reviews/Posts`
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
user_id | integer | not null
beer_id | integer | not null
brewery_id | integer | not null
venue_id | integer | not null
content | text 
photo_id | integer
rating| integer
* index: user_id
* index: beer_id
* index: brewery_id
* index: venue_id
***

## `Beers`
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
name | string | not null
type | string | not null
rating | float | not null
count | integer | not null
brewery_id | integer | not null
* index: name, unique
* index: brewery_id
***

## `Breweries`
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
name | string | not null
location | string | not null
category | string | not null
* index: name, unique
***

## `Venues`
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
name | string | not null
location | string | not null
category | string | not null
* index: name, unique
***

## `Badges`
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
name | string | not null
content | text | not null
logo_id | integer | not null
* index: name, unique
***

## `Friends`
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
friender_id | integer | not null
friended_id | integer | not null
* index: friender_id
* index: friended_id
***

## `Friend Requests`
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
requestor_id | integer | not null
receiver_id | integer | not null
* index: requestor_id
* index: receiver_id
***


## `Wishlist`
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
user_id | integer | not null
beer_id | integer | not null
* index: user_id
***

## `Favorite Breweries`
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
user_id | integer | not null
brewery_id | integer | not null
* index: user_id
***

## `User Badges`
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
user_id | integer | not null
badge_id | integer | not null
* index: user_id
***
