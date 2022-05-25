# Reviews
## /api/reviews
### GET
* gets all reviews and lazy loads related models
  * will be used for all review feed pages

### POST
* creates a new review

## /api/reviews/:reviewId
### GET
* gets a specific review with specified ID
  * will be used for Detailed Review Page

### PUT
* edits specific review with specified ID

### DELETE
* deletes specific review with specified ID

# Wines
## /api/wines
### GET
* returns all wines and lazy loads related models

### POST
* creates a new wine

## /api/wines/:wineId
### GET
* gets a specific wine with specified ID

### PUT
* edits a specific wine with specified ID

### DELETE
* deletes a specific wine with specified ID

# Users
## /api/users/:userId
### GET
* gets specific user with specified user ID
  * will be used for User Pages