#HTML 
- GET/ - StaticPagesController#root

# API Endpoints
## Users (Need to be able to create a user)
- GET /api/users - Returns user information 
- POST /api/users - Sign Up

## Products
- GET /api/products - return all products
- GET /api/products/:id - return specific product

## Reviews
- POST /api/review - Create review
- GET /api/review/:id/edit, edit a review
- PATCH /api/review//:id, update review
- PUT /api/review//:id, update review
- DELETE /api/review - Remove Review

## Cart Items
- GET /api/cartItems - returns all cartItems
- GET /api/review/:id/edit, edit cartItem (quantity)
- PATCH /api/review//:id, update cartItem
- PUT /api/review//:id, update cartItem
- DELETE /api/cartItems/:id - remove a cartItem

***


## Session (Signin/Signout)
- POST /api/session - Sign In
- DELETE /api/session -Sign Out

## Payment Details
- GET /api/paymentDetails - return payment details
- GET /api/paymentDetails/:id/edit, edit paymentDetails
- PATCH /api/paymentDetails/:id, update paymentDetails
- PUT /api/paymentDetails/:id, update paymentDetails
- DELETE /api/paymentDetails/:id - remove a paymentDetails


### All Routes (For reference)
- GET, /users, index action
- GET, /users/new, new action 
- POST, /users,  create action
- GET /users/:id, show action
- GET /users/:id/edit, edit action
- PATCH /users/:id, update action
- PUT /users/:id, update action
- DELETE /users/:id, delete action