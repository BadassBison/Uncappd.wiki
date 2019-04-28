# Database Associations

## `User Model`

```ruby
# User has many reviews
has_many: reviews,
primary_key: :id,
foreign_key: :user_id,
class_name: :Review

# User has many friended ids
has_many: friended_ids,
primary_key: :id,
foreign_key: :friended_id,
class_name: :Friend

# User has many friended friends
has_many: friends_added,
through: :friended_ids,
source: :friender

# User has many friender ids
has_many: friender_ids,
primary_key: :id,
foreign_key: :friender_id,
class_name: :Friend

# User has many friender friends
has_many: friends_accepted,
through: :friender_ids,
source: :friended

### Unsure if this will work
# User has many friends
has_many: friends,
through: :friends_added,
source: :friends_accepted

# User has many requested ids
has_many: requested_ids,
primary_key: :id,
foreign_key: :requested_id,
class_name: :FriendRequest

# User has many requested friends
has_many: requested_friends,
through: :requested_ids,
source: :requester

# User has many requester ids
has_many: requester_ids,
primary_key: :id,
foreign_key: :requester_id,
class_name: :FriendRequest

# User has many requester friends
has_many: requester_friends,
through: :requester_ids,
source: :requested

### Unsure if this will work
# User has many requests
has_many: requests,
through: :requested_friends,
source: :requester_friends

# User has one wishlist
has_many: wishlist,
primary_key: :id,
foreign_key: :user_id,
class_name: :Wishlist

# User has many badge id's
has_many: badge_ids,
primary_key: :id,
foreign_key: :user_id,
class_name: :UserBadge

# User has many badges
has_many: badges,
through: :badge_ids,
source: :badge_id

# User has many favorite brewery id's
has_many: favorite_breweries_ids,
primary_key: :id,
foreign_key: :user_id,
class_name: :FavoriteBrewery

# User has many favorite breweries
has_many: favorite_breweries,
through: :favorite_breweries_ids,
source: :breweries
```

## `Review/Post Model`

```ruby
# Review belongs to a user
belongs_to: user,
primary_key: :id,
foreign_key: :user_id,
class_name: :User

# Review belongs to a beer
belongs_to: beer,
primary_key: :id,
foreign_key: :beer_id,
class_name: :Beer

# Review belongs to a brewery
belongs_to: brewery,
primary_key: :id,
foreign_key: :brewery_id,
class_name: :Brewery

# Review belongs to a venue
belongs_to: venue,
primary_key: :id,
foreign_key: :venue_id,
class_name: :Venue
```

## `Beer Model`

```ruby
# Beer belongs to a brewery
belongs_to: brewery,
primary_key: :id,
foreign_key: :brewery_id,
class_name: :Brewery

# Beer has many reviews
has_many: reviews,
primary_key: :id,
foreign_key: :beer_id,
class_name: :Review

# Beer has many fan ids
has_many: fan_ids,
primary_key: :id,
foreign_key: :user_id,
class_name: :Wishlist

# Beer has many fans
has_many: fans,
through: :fan_ids,
source: :user
```

## `Brewery Model`

```ruby
# Brewery has many reviews
has_many: reviews,
primary_key: :id,
foreign_key: :brewery_id,
class_name: :Review

# Brewery has many beers
has_many: beers,
primary_key: :id,
foreign_key: :brewery_id,
class_name: Beer

# Brewery has many fan_id's
has_many: fan_ids,
primary_key: :id,
foreign_key: :brewery_id,
class_name: :FavoriteBrewery

# Brewery has many fans
has_many: fans,
through: :fan_ids,
source: :user
```

## `Venue Model`

```ruby
# Venue has many reviews
has_many: reviews,
primary_key: :id,
foreign_key: :review_id,
class_name: :Review
```

## `Badge Model`

```ruby
# Badge has many user_ids
has_many: user_ids,
primary_key: :id,
foreign_key: :user_id,
class_name: :UserBadge

# Badge has many users
has_many: users,
through: :user_ids,
source: :User
```

## `Friend Model`

```ruby
# Friender belongs to user
belongs_to: friender,
primary_key: :id,
foreign_key: :friender_id,
class_name: :User

# Friended belongs to user
belongs_to: friended,
primary_key: :id,
foreign_key: :friended_id,
class_name: :User
```

## `FriendRequest Model`

```ruby
belongs_to: requester,
primary_key: :id,
foreign_key: :requester_id,
class_name: :User

belongs_to: requested,
primary_key: :id,
foreign_key: :requested_id,
class_name: :User
```

## `Wishlist Model`

```ruby
# Wishlist belongs to user
belongs_to: user,
primary_key: :id,
foreign_key: :user_id,
class_name: :User

# Wishlist belongs to beer
belongs_to: beer,
primary_key: :id,
foreign_key: :beer_id,
class_name: :Beer
```

## `FavoriteBrewery Model`

```ruby
# FavoriteBrewery belongs to user
belongs_to: user,
primary_key: :id,
foreign_key: :user_id,
class_name: :User

# FavoriteBrewery belongs to brewery
belongs_to: user,
primary_key: :id,
foreign_key: :brewery_id,
class_name: :Brewery
```

## `UserBadge Model`

```ruby
# UserBadge belongs to user
belongs_to: user,
primary_key: :id,
foreign_key: :user_id,
class_name: :User

# UserBadge belongs to badge
belongs_to: badge,
primary_key: :id,
foreign_key: :badge_id,
class_name: :Badge
```