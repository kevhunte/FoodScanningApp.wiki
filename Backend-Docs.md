# Endpoints

Endpoints called without a valid token will receive a 401 response

## User

Request Headers: Authorization: "Bearer {Token}"

### GET - /user/{userId}/profile/

Returns an object of the user's information.

Response Codes: 200, 404, 500

Response Body: TBD

### POST - /user/profile/

Creates a new user.

Request Body: TBD

Response Codes: 201, 400, 500

Response Body: 
On Success - 201
{
 id: ""
}

On Failure - 400
{
ErrorMessage: ""
}

On Internal Server Error - 500
{
ErrorMessage: ""
}

### PATCH - /user/{userId}/profile/

Updates a user's information. Only allowed for owner of the profile.

Request Body: TBD

Response Codes: 201, 400, 404, 500

Response Body: TBD

## Followers

Request Headers: Authorization: "Bearer {Token}"

### GET - /user/{userId}/followers/

Returns a list of individuals following a user.

Response Codes: 200, 404, 500

Response Body: TBD

### PATCH - /user/{userId}/followers/

Updates the relationship between the user and one of their followers.

Request Body: TBD

Response Codes: 201, 400, 404, 500

Response Body: TBD

### DELETE - /user/{userId}/followers/{otherUserId}/

Removes a follower from the user's list. Also will remove the user from the follower's list.

Response Codes: 200, 404, 500

Response Body: TBD

## Following

Request Headers: Authorization: "Bearer {Token}"

### GET - /user/{userId}/following/

Returns a list of individuals the user is following.

Response Codes: 200, 404, 500

Response Body: TBD

### POST - /user/{userId}/following/

Allows the user to follow an individual. Also updates the individual's list of followers.

Request Body: TBD

Response Codes: 201, 400, 404, 500

Response Body: 
On Success - 201
{
 id: ""
}

On Failure - 400
{
ErrorMessage: ""
}

On User Not Found - 404
{
ErrorMessage: ""
}

On Internal Server Error - 500
{
ErrorMessage: ""
}

### DELETE - /user/{userId}/following/{otherUserId}/

Allows a user to unfollow an individual.

Response Codes: 200, 404, 500

Response Body: TBD

## Favorites

Request Headers: Authorization: "Bearer {Token}"

### GET - /user/{userId}/favorites/{favoriteFolderNumber}/

Returns a list of favorites for a particular folder. Returns the first folder by default.

Response Codes: 200, 404, 500

Response Body: TBD

### POST - /user/{userId}/favorites/

Adds a food item to the user's folder.

Request Body: TBD

Response Codes: 201, 400, 404, 500

Response Body: 
On Success - 201
{
 id: ""
}

On Failure - 400
{
ErrorMessage: ""
}

On User Not Found - 404
{
ErrorMessage: ""
}

On Internal Server Error - 500
{
ErrorMessage: ""
}

### DELETE - /user/{userId}/favorites/{favoriteFolderNumber}/item/{foodId}/

Removes a food item from the user's folder.

Response Codes: 200, 404, 500

Response Body: TBD

## CalorieTracker

Request Headers: Authorization: "Bearer {Token}"

### GET - /user/{userId}/calorietracker/item/{calorieTrackerId}/

Returns an individual calorie tracker record.

Response Codes: 200, 404, 500

Response Body: TBD

### GET - /user/{userId}/calorietracker/

Returns a list of foods a user has eaten.

Response Codes: 200, 404, 500

Response Body: TBD

### POST - /user/{userId}/calorietracker/

Creates a calorie entry.

Request Body: TBD

Response Codes: 201, 400, 404, 500

Response Body: 
On Success - 201
{
 id: ""
}

On Failure - 400
{
ErrorMessage: ""
}

On User Not Found - 404
{
ErrorMessage: ""
}

On Internal Server Error - 500
{
ErrorMessage: ""
}

### PATCH - /user/{userId}/calorietracker/item/{calorieTrackerId}/

Updates a calorie entry.

Request Body: TBD

Response Codes: 201, 400, 404, 500

Response Body: TBD

### DELETE - /user/{userId}/calorietracker/item/{calorieTrackerId}/

Removes a calorie entry.

Response Codes: 200, 404, 500

Response Body: TBD

## Food

Request Headers: Authorization: "Bearer {Token}"

### GET - /food/{foodId}/

Returns the information about a food item.

Response Codes: 200, 404, 500

Response Body: 
{
  foodId: ID
  name: String
  ingredients: String
  servingSize: Int
  servingSizeUnit: String
  labelNutrients: {
    fat: { value: Int },
    saturatedFat: { value: Int },
    transFat: { value: Int },
    cholesterol: { value: Int},
    sodium: { value: Int },
    carbohydrates: { value: Int },
    fiber: { value: Int },
    sugars: { value: Int },
    protein: { value: Int },
    calcium: { value: Int },
    iron: { value: Int },
    potassium: { value: Int },
    calories: { value: Int }
  }
}

## Store

Request Headers: Authorization: "Bearer {Token}"

### GET - /store/{storeId}/

Returns the information about a store.

Response Codes: 200, 404, 500

Response Body: TBD

### GET - /store/items/{foodId}/?long={longitude}&lat={latitude}&radius={radius}

Returns a list of stores that contain a food item. Radius is an optional query string, and will default to 2000 meters by default of the given coordinates.

Response Codes: 200, 404, 500

Response Body:

200 - [{"formatted_address":"95 E Houston St, New York, NY 10002, United States","geometry":{"location":{"lat":40.7238246,"lng":-73.99231019999999},"viewport":{"northeast":{"lat":40.72523857989272,"lng":-73.99092327010727},"southwest":{"lat":40.72253892010727,"lng":-73.99362292989271}}},"name":"Whole Foods Market","opening_hours":{"open_now":true},"photos":[{"height":4032,"html_attributions":["<a href=\"https://maps.google.com/maps/contrib/103579957491410786911\">Jolene Stahn</a>"],"photo_reference":"ATtYBwKgLSWQOurl8eeRKoaFvZZYpBS18KB4aWsXiGWjC5vPYNIZoIVmcebti__3lb5_r40B6Zx2DF9_OYd6_vHx_6Q_sfjQpgscjtKBSA8-f5vzC1IacC64-s_JKdB2_hvd-_HbXZdfuSZv-plGPgEhRozwTypXJ9kECo0Z_VhrXeERp4KB","width":3024}]}]

404 - {"ErrorMessage":"Food not found"}

400 - {"ErrorMessage":"foodId, long, and lat are required. E.g. /store/items/{foodId}/?long={longitude}&lat={latitude}"}
