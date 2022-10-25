## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```


### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "demo@aa.io",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "username": "demo@aa.io",
      "email": "password"
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

   ```json
   {
    "errors": [
        "email : Email provided not found.",
        "password : No such user exists."
    ]
   }
   ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "username": "aapAcademy",
        "email": "aa@aa.com",
        "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "email": "aa@aa.com",
        "id": 7,
        "username": "aapAcademy"
    }

    ```

* Error response: User already exists with the specified email
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "username : Username is already in use.",
            "email : Email address is already in use."
        ]
    }

    ```
## ITEMS

### Get all Items

Returns all the items.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/items
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Items":[
        {
          "id": 1,
          "name": "Chocolate Cream Cold Brew",
          "description": "Cold Brew sweetened with vanilla syrup and topped with a silky, chocolaty cream cold foam.",
          "calories": 250,
          "price": 5.25,
          "image_url": "image.url",
          "drink_category": "Cold Brew",
         }
          ],
          "Reviews":[
            {
                "id": 1,
                "item_id": 1,
                "user_id": 2,
                "star_rating": 5,

            }
          ]
    }
    ```
### Get details of a Item from an id

Returns the details of an item specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/items/:itemId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "name": "Chocolate Cream Cold Brew",
          "description": "Humanity has long been obsessed with eating small,",
          "calories": 250,
          "price": 5.25,
          "image_url": "image.url",
           
          ,
          "Reviews":[
            {
                "id": 1,
                "item_id": 1,
                "user_id": 2,
                "star_rating":5,

            }
          ]
    }
    ```

* Error response: Couldn't find a Item with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json

    {
      "errors": [
        "message": "Item couldn't be found",
      ]
      "statusCode": 404
    }
    ```
### Edit a customized item

Updates and returns an existing item.

* Require Authentication: true
* Require proper authorization: Item must belong to the current user
* Request
  * Method: PUT
  * URL: /api/items/:customizedItemId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user_id": 1,
       "item_id": 1,
       "customization_options: []
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "owner_id": 1,
      
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {

      }
    }
    ```

* Error response: Couldn't find a customized item with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Item couldn't be found",
      "statusCode": 404
    }
    ```
### Delete a customized item

Deletes an existing item.

* Require Authentication: true
* Require proper authorization: Item must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/items/:customizedItemId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find an Item with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Item couldn't be found",
      "statusCode": 404
    }
    ```