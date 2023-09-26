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
      "message": "Authentication required!"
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
      "message": "FORBIDDEN"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: false
* Request
  <!--!!START SILENT -->
  * Method: GET
  * URL: /api/users/current
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 2,
        "email": "marnie@aa.io",
        "username": "marnie"
      } 
    }
    ```

* Successful Response when there is no logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": "No user logged in!"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  <!--!!START SILENT -->
  * Method: POST
  * URL: /api/auth/login
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "marnie@aa.io",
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
      "user": {
        "id": 2,
        "email": "marnie@aa.io",
        "username": "marnie"
      } 
    }
    ```

* Error response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
        "email": "Email provided not found",
        "password": "Password was incorrect"
      ]
    }
    ```

## RESTAURANTS

### Get all restaurants

Returns all the restaurants.

* Require Authentication: false
* Request
  <!--!!START SILENT -->
  * Method: GET
  * URL: /api/restaurants/
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "restaurants": [
        {
          "id": 1,
          "owner_id": 2,
          "address": "865 Market Street",
          "open_hours": "11am",
          "close_hours": "8pm",
          "price": 1,
          "city": "San Francisco",
          "state": "California",
          "type": "Asian",
          "name": "Panda Express",
          "image_url": "https://d1ralsognjng37.cloudfront.net/2c9841a7-c2e5-4202-bcb4-dc7cff46c668.jpeg"
          "created_at": "Mon, 25 Sep 2023 18:11:47 GMT",
          "updated_at": "Mon, 25 Sep 2023 18:11:47 GMT",
          "avg_rating": 4.5,
          "num_reviews": 2
        }
      ]
    }
    ```

### Get all Restaurants owned by the Current User

Returns all the restaurants owned (created) by the current user.

* Require Authentication: true
* Request
  <!--!!START SILENT -->
  * Method: GET
  * URL: /api/restaurants/current
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "restaurants": [
        {
          "id": 1,
          "owner_id": 2,
          "address": "865 Market Street",
          "open_hours": "11am",
          "close_hours": "8pm",
          "price": 1,
          "city": "San Francisco",
          "state": "California",
          "type": "Asian",
          "name": "Panda Express",
          "image_url": "https://d1ralsognjng37.cloudfront.net/2c9841a7-c2e5-4202-bcb4-dc7cff46c668.jpeg"
          "created_at": "Mon, 25 Sep 2023 18:11:47 GMT",
          "updated_at": "Mon, 25 Sep 2023 18:11:47 GMT",
          "avg_rating": 4.5,
          "num_reviews": 2
        }
      ]
    }
    ```

### Get details of a Restaurant from an id

Returns the details of a spot specified by its id.

* Require Authentication: false
* Request
  <!--!!START SILENT -->
  * Method: GET
  * URL: /api/restaurants/:restaurantId
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "owner_id": 2,
      "address": "865 Market Street",
      "open_hours": "11am",
      "close_hours": "8pm",
      "price": 1,
      "city": "San Francisco",
      "state": "California",
      "type": "Asian",
      "name": "Panda Express",
      "image_url": "https://d1ralsognjng37.cloudfront.net/2c9841a7-c2e5-4202-bcb4-dc7cff46c668.jpeg"
      "created_at": "Mon, 25 Sep 2023 18:11:47 GMT",
      "updated_at": "Mon, 25 Sep 2023 18:11:47 GMT",
      "avg_rating": 4.5,
      "num_reviews": 2
    }
    ```

* Error response: Couldn't find a Spot with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Restaurant not found!"
    }
    ```

### Create a Restaurant

Creates and returns a new spot.

* Require Authentication: true
* Request
  <!--!!START SILENT -->
  * Method: POST
  * URL: /api/restaurants/
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "address": "1234 Main",
        "city": "Cali",
        "state": "California",
        "name": "Restaurant",
        "type": "Asian",
        "price": 1,
        "open_hours": "12:00",
        "close_hours": "22:00",
        "image_url": "https://hips.hearstapps.com/hmg-prod/images/guy-fieri-at-chicken-guy-at-disney-springs- 
    1535718824.jpg"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "address": "1234 Main",
        "city": "Cali",
        "state": "California",
        "name": "Restaurant",
        "type": "Asian",
        "price": 1,
        "id": 16, 
        "owner_id": 2
        "open_hours": "12:00",
        "close_hours": "22:00",
        "image_url": "https://hips.hearstapps.com/hmg-prod/images/guy-fieri-at-chicken-guy-at-disney-springs- 
    1535718824.jpg"
        "created_at": "Mon, 25 Sep 2023 18:11:47 GMT",
        "updated_at": "Mon, 25 Sep 2023 18:11:47 GMT",
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "address": [
          "This field is required.",
        ],
        "city": [
          "This field is required."
        ],
        "close_hours": [
          "Opening hours must have at least 4 characters!"
        ],
        "state": [
          "This field is required."
        ],
        "name": [
          "This field is required."
        ],
        "open_hours": [
          "Opening hours must have at least 4 characters!"
        ],
        "type": [
          "This field is required."
        ],
        "price": [
          "This field is required."
        ],
        "image_url": [
          "This field is required."
        ]
      }
    }
    ```

### Edit a Restaurant

Updates and returns an existing restaurant.

* Require Authentication: true
* Require proper authorization: Restaurant must belong to the current user
* Request
  <!--!!START SILENT -->
  * Method: PUT
  * URL: /api/restaurants/:restaurantId
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "address": "1234 Main",
        "city": "Cali",
        "state": "Californiazzzz",
        "name": "Restaurantzzzz",
        "type": "Asianz",
        "price": 1,
        "open_hours": "12:00",
        "close_hours": "22:00",
        "image_url": "https://hips.hearstapps.com/hmg-prod/images/guy-fieri-at-chicken-guy-at-disney-springs- 
    1535718824.jpg"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "address": "1234 Main",
        "city": "Cali",
        "state": "Californiazzzzz",
        "name": "Restaurantzzzz",
        "type": "Asianz",
        "price": 1,
        "id": 16, 
        "owner_id": 2
        "open_hours": "12:00",
        "close_hours": "22:00",
        "image_url": "https://hips.hearstapps.com/hmg-prod/images/guy-fieri-at-chicken-guy-at-disney-springs- 
    1535718824.jpg"
        "created_at": "Mon, 25 Sep 2023 18:11:47 GMT",
        "updated_at": "Mon, 25 Sep 2023 18:11:47 GMT",
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "address": [
          "This field is required.",
        ],
        "city": [
          "This field is required."
        ],
        "close_hours": [
          "Opening hours must have at least 4 characters!"
        ],
        "state": [
          "This field is required."
        ],
        "name": [
          "This field is required."
        ],
        "open_hours": [
          "Opening hours must have at least 4 characters!"
        ],
        "type": [
          "This field is required."
        ],
        "price": [
          "This field is required."
        ],
        "image_url": [
          "This field is required."
        ]
      }
    }
    ```

### Delete a Restaurant

Deletes an existing restaurant.

* Require Authentication: true
* Require proper authorization: Spot must belong to the current user
* Request
  <!--!!START SILENT -->
  * Method: DELETE
  * URL: /api/restaurants/:restaurantId
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Delete successful!"
    }
    ```

## MENU ITEMS

### Get all Menu Items of the Current Restaurant

Returns all the menu items of the current restaurant.

* Require Authentication: false
* Request
  <!--!!START SILENT -->
  * Method: GET
  * URL: /api/restaurants/:restaurantId/menuitems
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    [
        {
            "calories": null,
            "created_at": "Mon, 25 Sep 2023 19:56:55 GMT",
            "description": "Combo includes a choice of regular signature side and a drink.",
            "id": 7,
            "imageUrl": "https://cdn.sanity.io/images/czqk28jt/prod_plk_us/040d6013f38b1d2958d5ea83cb807bd22365669a- 2000x1333.png",
            "name": "Classic Chicken Sandwich Combo",
            "price": 13.49,
            "restaurantId": 2,
            "updated_at": "Mon, 25 Sep 2023 19:56:55 GMT"
        }
    ]
    ```

### Get details of a Menu Item by Menu Item Id

Returns the details of a menu item specified by its id.

* Require Authentication: false
* Request
  <!--!!START SILENT -->
  * Method: GET
  * URL: /api/menuitems/:menuItemId
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "calories": null,
        "created_at": "Mon, 25 Sep 2023 19:56:55 GMT",
        "description": "Includes a choice of regular signature side, a biscuit and a drink. *Weight based on pre-cooked shrimp weight.",
        "id": 9,
        "imageUrl": "https://cdn.sanity.io/images/czqk28jt/prod_plk_us/e3c9701e8f79342a66026736cd07481e4d16d0ee-2000x1333.png",
        "name": "Quarter Pound Popcorn Shrimp Combo",
        "price": 13.79,
        "restaurantId": 2,
        "updated_at": "Mon, 25 Sep 2023 19:56:55 GMT"
    }
    ```

* Error response: Couldn't find a Spot with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Menu Item not found!"
    }
    ```

### Create a Menu Item

Creates and returns a new menu item.

* Require Authentication: true
* Request
  <!--!!START SILENT -->
  * Method: POST
  * URL: /api/restaurants/:restaurantId/createmenuitem
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "name": "Bourbon Street Chicken & Shrimp",
        "size": "Medium"
        "calories": 790,
        "price": 29.19,
        "description": "Let the good times roll with Cajun-seasoned chicken and blackened shrimp in buttery garlic and parsley, served sizzling on a cast iron platter with sautéed mushrooms and onions. Served with your choice of side.",
        "image_url": "https://applebeescanada.com/wp-content/uploads/2020/12/bourbon-st-chicken-shrimp-mashed-potatoes-applebees-canada.jpg"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "calories": 790,
        "created_at": "Mon, 25 Sep 2023 19:56:55 GMT",
        "description": "Let the good times roll with Cajun-seasoned chicken and blackened shrimp in buttery garlic and parsley, served sizzling on a cast iron platter with sautéed mushrooms and onions. Served with your choice of side.",
        "id": 91,
        "imageUrl": "https://applebeescanada.com/wp-content/uploads/2020/12/bourbon-st-chicken-shrimp-mashed-potatoes-applebees-canada.jpg",
        "name": "Bourbon Street Chicken & Shrimp",
        "price": 29.19,
        "restaurantId": 2,
        "updated_at": "Mon, 25 Sep 2023 19:56:55 GMT"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "calories": [
          "Calories must be an integer greater than 0!",
        ],
        "name": [
          "This field is required."
        ],
        "price": [
          "Price must be between 0 and 10,000 USD!"
        ]
      }
    }
    ```

### Delete a Menu Item

Deletes an existing menu item.

* Require Authentication: true
* Require proper authorization: Menu item's restaurant must belong to the current user
* Request
  <!--!!START SILENT -->
  * Method: DELETE
  * URL: /api/menuitems/:menuitemId
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Delete successful!"
    }
    ```