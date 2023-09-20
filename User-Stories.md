# Users (Full CRUD)

## Feature: Log In
* As a site visitor (when not signed in), I want to be able to sign in from any page.
* As an authenticated user, I want to refresh any page I'm on and stay signed in.
* As a website tester, I will have access to a demo account which allows for functionalities reserved only for authenticated users.

## Feature: User Menu and Log Out
* As an authenticated user (signed in), I want to be able to sign out from any page.
* As an authenticated user, I want to be able to access my account information from any page.

## Feature: Sign Up
* As a site visitor, I want to quickly create an account from any page that serves as a directory.
* As a new user, I want to be able to automatically sign in when I create a new account.
* As a site visitor, if I make a mistake while creating my account, I want to be able to see messages notifying me of what is wrong (could be one or more errors).

## Feature: Manage Account Page
* As an authenticated user, I am able to update my own account details.
* As an authenticated user I am able to delete my own account.

# Restaurants (Full CRUD)

## Feature: Landing Page - List of All Restaurants
* As a site visitor or authenticated user, I want to see a list of restaurants I can buy from with a thumbnail image, address, and ratings.

## Feature: View Restaurant Details
* As a site visitor or authenticated user, I want to see a banner on the restaurant's details page with:
  * The name and address
  * Ratings/reviews, food category
  * Thumbnail images, names, and prices of all menu items

## Feature: Create/add a restaurant
* As an authenticated user, I want to create a restaurant to include in the restaurant directory.
* As an authenticated user, if I make a mistake while creating a restaurant, I want useful error messages (a.k.a. validation).
* As an authenticated user, when I successfully create a restaurant, I want to see its details page immediately.

## Feature: Manage Restaurants
* As an authenticated user, I want to be able to view the restaurants that I own in one place.
* As an authenticated user, I want to be able to update a restaurant that I own.
* As an authenticated user, I want to be able to remove a restaurant that I own from the YummyEats directory.
* As an authenticated user, if I own no restaurants, I want to see a friendly message prompting me to add one.

## Feature: Update a Restaurant
* As an authenticated user, I want to update a restaurant that I own.

## Feature: Delete a Restaurant
* As an authenticated user, I want to delete a restaurant that I own.
* As an authenticated user, I want to be prompted to confirm deleting a restaurant before it happens.

# Reviews (Full CRUD)

## Feature: View Rating and Reviews
* As a site visitor or authenticated user, when viewing the landing page, I want to see the rating of each restaurant (average rounded to 1 decimal place).
* As a site visitor or authenticated user, when viewing the restaurant detail page, I want to see the average rating for the restaurant rounded to the nearest single decimal place, followed by the number of reviews posted for that restaurant.
* As an authenticated user, if there are no reviews yet, I should see a prompt encouraging me to leave the first review.
* As an authenticated user, I should only be able to leave a review if I have not left a review on the restaurant or if I am not the owner of the restaurant.
* As a site visitor or authenticated user, when viewing the restaurant detail page, I want to see the reviews posted for the restaurant with:
  * User's first name
  * Date of review
  * User's review in text and in stars

## Feature: Create a review
* As an authenticated user, when viewing a restaurant's details, I want to leave a review about that restaurant.
* As an authenticated user, when posting a review, I want to set a star rating from 1 to 5.
* As an authenticated user, when posting a review, if I forgot to enter text or a rating for the message, I want to see a friendly error.

## Feature: Manage Reviews
* As an authenticated user, I want to be able to view the reviews that I have posted in one place.
* As an authenticated user, I want to be able to update a review that I posted.
* As an authenticated user, I want to be able to remove a review that I own from the restaurant's detail page.

## Feature: Update a Review
* As an authenticated user, I want to update a review that I posted.

## Feature: Delete a Review
* As an authenticated user, I want to delete a review that I posted.
* As an authenticated user, I want to be prompted to confirm deleting a review before it happens.

# Menu Items (Partial CRD)

## Feature: View Menu Item Details
* As a site visitor or authenticated user, I want to see a thumbnail image of the menu item with:
  * Name and price
  * Description
  * Quantity dropdown
* As an authenticated user, I will see a "Buy Now" button that will enable me to purchase the indicated menu item.

## Feature: Create a menu item
* As an authenticated user, I can only create a menu item if I am the restaurant owner.
* As an authenticated user, if I make a mistake while creating the menu item, I want useful error messages (a.k.a. validation).
* As an authenticated user, when I successfully create a menu, I want to see it within the restaurant's detail page and be redirected to the menu item's detail page.

## Feature: Delete a Menu Item
* As an authenticated user, I want to delete a menu item for my restaurant.
* As an authenticated user, I want to be prompted to confirm deleting a menu item before it happens.

# Extra Features 

## Feature: Header
* As a site visitor or authenticated user, I want to see a logo in the upper left of every page so that I know which site I'm on.
* As a site visitor or authenticated user, when I click the logo, I want to return to the home page.
* As a site visitor or authenticated user, I want to see the name of the application in the browser tab so that I can quickly find this app when I have other tabs open.
* As a site visitor, I want quick access to the "Log In" or "Sign Up" button in the upper right of every page (actions/flow are in a separate feature).
* As an authenticated user, I want quick access to a button to open the User Menu (menu/actions are in a separate feature).

## Feature: Footer
* As a site visitor or authenticated user, I can see footer information about the website at the bottom of every page.