# Endpoints


## User

Request Headers: Authorization: "Bearer {Token}"

### GET - /user/{userId}/profile/

Returns an object of the user's information.

Response Code: TBD

Response Body: TBD

### POST - /user/profile/

Creates a new user.

Request Body: TBD

Response Code: TBD

Response Body: TBD

### PATCH - /user/{userId}/profile/

Updates a user's information. Only allowed for owner of the profile.

Request Body: TBD

Response Code: TBD

Response Body: TBD

## Followers

Request Headers: Authorization: "Bearer {Token}"

### GET - /user/{userId}/followers/

Returns a list of individuals following a user.

Request Body: TBD

Response Code: TBD

Response Body: TBD

### PATCH - /user/{userId}/followers/

Updates the relationship between the user and one of their followers.

Request Body: TBD

Response Code: TBD

Response Body: TBD

### DELETE - /user/{userId}/followers/{otherUserId}/

Removes a follower from the user's list. Also will remove the user from the follower's list.

Request Body: TBD

Response Code: TBD

Response Body: TBD

## Following

Request Headers: Authorization: "Bearer {Token}"

### GET - /user/{userId}/following/

Returns a list of individuals the user is following.

Request Body: TBD

Response Code: TBD

Response Body: TBD

### POST - /user/{userId}/following/

Allows the user to follow an individual. Also updates the individual's list of followers.

Request Body: TBD

Response Code: TBD

Response Body: TBD

### DELETE - /user/{userId}/following/{otherUserId}/

Allows a user to unfollow an individual.

Request Body: TBD

Response Code: TBD

Response Body: TBD

## Favorites

Request Headers: Authorization: "Bearer {Token}"

### GET - /user/{userId}/favorites/{favoriteFolderNumber}/

Returns a list of favorites for a particular folder. Returns the first folder by default.

Request Body: TBD

Response Code: TBD

Response Body: TBD

### POST - /user/{userId}/favorites/

Adds a food item to the user's folder.

Request Body: TBD

Response Code: TBD

Response Body: TBD

### DELETE - /user/{userId}/favorites/{favoriteFolderNumber}/item/{foodId}/

Removes a food item from the user's folder.

Request Body: TBD

Response Code: TBD

Response Body: TBD

## CalorieTracker

Request Headers: Authorization: "Bearer {Token}"

### GET - /user/{userId}/calorietracker/item/{calorieTrackerId}/

Returns an individual calorie tracker record.

Request Body: TBD

Response Code: TBD

Response Body: TBD

### GET - /user/{userId}/calorietracker/

Returns a list of foods a user has eaten.

Request Body: TBD

Response Code: TBD

Response Body: TBD

### POST - /user/{userId}/calorietracker/

Creates a calorie entry.

Request Body: TBD

Response Code: TBD

Response Body: TBD

### PATCH - /user/{userId}/calorietracker/item/{calorieTrackerId}/

Updates a calorie entry.

Request Body: TBD

Response Code: TBD

Response Body: TBD

### DELETE - /user/{userId}/calorietracker/item/{calorieTrackerId}/

Removes a calorie entry.

Request Body: TBD

Response Code: TBD

Response Body: TBD

## Food

Request Headers: Authorization: "Bearer {Token}"

### GET - /food/{foodId}/

Returns the information about a food item.

Request Body: TBD

Response Code: TBD

Response Body: TBD

## Store

Request Headers: Authorization: "Bearer {Token}"

### GET - /store/{storeId}/

Returns the information about a store.

Request Body: TBD

Response Code: TBD

Response Body: TBD

### GET - /store/items/{foodId}/

Returns a list of stores that contain a food item.

Request Body: TBD

Response Code: TBD

Response Body: TBD
