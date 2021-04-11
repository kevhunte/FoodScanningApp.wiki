# Endpoints


## User

# GET - /user/profile/{userId}/

Returns an object of the user's information.

# POST - /user/profile/

# PATCH - /user/profile/{userId}/

## Followers

# GET - /user/followers/{userId}/

# DELETE - /user/followers/{userId}/{otherUserId}/

## Following

# GET - /user/following/{userId}/

# DELETE - /user/following/{userId}/{otherUserId}/

## Favorites

# GET - /user/favorites/{userId}/folder/{favoriteFolderNumber}/

# POST - /user/favorites/

# DELETE - /user/favorites/{userId}/folder/{favoriteFolderNumber}/


## CalorieTracker

# GET - /user/calorietracker/{userId}/

# POST - /user/calorietracker/

# PATCH - /user/calorietracker/{userId}/item/{calorieTrackerId}/

# DELETE - /user/calorietracker/{userId}/item/{calorieTrackerId}/


## Food

# GET - /food/{foodId}/

## Store

# GET - /store/items/{foodId}/
