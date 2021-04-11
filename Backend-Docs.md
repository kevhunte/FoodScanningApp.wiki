# Endpoints


## User

GET - /user/profile/{userId}/

POST - /user/profile/

PATCH - /user/profile/{userId}/

## Favorites

GET - /user/favorites/{userId}/folder/{favoriteFolderNumber}/

POST - /user/favorites/

DELETE - /user/favorites/{userId}/folder/{favoriteFolderNumber}/


## CalorieTracker

GET - /user/calorietracker/{userId}/

POST - /user/calorietracker/

PATCH - /user/calorietracker/{userId}/item/{calorieTrackerId}/

DELETE - /user/calorietracker/{userId}/item/{calorieTrackerId}/


## Food

GET - /food/{foodId}/

## Store

GET - /store/items/{foodId}/
