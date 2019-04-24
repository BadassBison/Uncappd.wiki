# Database Schema
## Users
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
***

## Reviews/Posts
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
user_id | integer | not null
beer_id | integer | not null
brewery_id | integer | not null
content | text 
photo_id | integer
rating| integer
***

## Beers
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
name | string | not null
type | string | not null
brewery_id | integer | not null
***

## Breweries
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
name | string | not null
location | string | not null
category | string | not null
***

## Venues
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
name | string | not null
location | string | not null
category | string | not null
***

## Badges
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
name | string | not null
content | text | not null
logo_id | integer | not null
***

## Friends
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
user_1 | integer | not null
user_2 | integer | not null
***

## Wishlist
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
user_id | integer | not null
beer_id | integer | not null
***

## Favorite Breweries
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
user_id | integer | not null
brewery_id | integer | not null
***

## User Badges
Column Name | Date Type | Content
------------|-----------|--------
id | integer | primary key, auto increment
user_id | integer | not null
badge_id | integer | not null
***
