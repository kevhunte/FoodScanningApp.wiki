# Endpoints


## User

### GET - /user/{userId}/profile/

Returns an object of the user's information.

Request Body: TBD

Response Code: TBD

Response Body: TBD

### POST - /user/profile/

### PATCH - /user/{userId}/profile/

## Followers

### GET - /user/{userId}/followers/

### PATCH - /user/{userId}/followers/

### DELETE - /user/{userId}/followers/{otherUserId}/

## Following

### GET - /user/{userId}/following/

### POST - /user/{userId}/following/

### DELETE - /user/{userId}/following/{otherUserId}/

## Favorites

### GET - /user/{userId}/favorites/{favoriteFolderNumber}/

### POST - /user/{userId}/favorites/

### DELETE - /user/{userId}/favorites/{favoriteFolderNumber}/item/{foodId}/


## CalorieTracker

### GET - /user/{userId}/calorietracker/

### POST - /user/{userId}/calorietracker/

### PATCH - /user/{userId}/calorietracker/item/{calorieTrackerId}/

### DELETE - /user/{userId}/calorietracker/item/{calorieTrackerId}/


## Food

### GET - /food/{foodId}/

## Store

### GET - /store/{storeId}/

### GET - /store/items/{foodId}/
