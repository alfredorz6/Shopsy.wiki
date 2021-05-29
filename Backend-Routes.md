# **HTML**

***
* `GET /StaticPagesController#root`
***

# **API Endpoints**

***

## **users**
* `POST /api/users` - create account

***
## **session**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

***
## **stores**
* `POST /api/stores` - creates a store
* `POST /api/:store_id/products` - creates product listing

***
## **products**
* `GET /api/products` - returns the list of products
* `GET /api/products/:id` - returns product page
* `PATCH /api/products/:id` - edit a product
* `DELETE /api/products/:id` - remove a product

***
## **reviews**
* `GET /api/products/:id/reviews`- see product reviews
* `POST /api/products/:id/reviews`- review a product
* `PATCH /api/reviews/:id` - edits review
* `DELETE /api/reviews/:id` - deletes review

***
## **cart**
* `GET /api/carts/:user_id` - shows cart and content
* `PATCH /api/carts/:user_id` - edits cart

 