This project utilizes Redux for managing state. The utilized store shape for managing state is represented below.

## Overall Shape: {session, restaurants, reviews, bookings}

```js
store = {
  session: {},

  restaurants: {
    allRestaurants: {
      [restaurantId]: {
        restaurantData,
      },
    },
    singleRestaurant: {
      restaurantData,
      Owner: {
        ownerData,
      },
    },
  },

  reviews: {
    restaurant: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
      },
    },
    user: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Restaurant: {
          restaurantData,
        },
      },
    },
  },

  menuItems: {
    allMenuItems: {
      [menuItemId]: {
        menuItemData,
      },
    },
    singleMenuItem: {
      menuItemData,
      Restaurant: {
        restaurantData,
      },
    },
  },

};
```
