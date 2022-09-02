#HTML 
- GET/ - StaticPagesController#root

# API Endpoints
## Users (Need to be able to create a user)
- GET /api/users/:id - Returns user information 
- POST /api/users - Sign Up

## Products
- GET /api/products - return all products
- GET /api/products/:id - return specific product

## Reviews
- GET /api/review/:id - find a review
- POST /api/review - Create review
- GET /api/review/:id/edit, edit a review
- PATCH /api/review/:id, update review
- DELETE /api/review/:id - Remove Review

## Cart Items
- GET /api/cartItems - returns all cartItems
- GET /api/cartItem/:id/edit, edit cartItem (quantity)
- PATCH /api/cartItem/:id, update cartItem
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