# User Authentication:
**Sign Up**

* As a new user on the site, I want to be able to sign up and have an account.
* When I'm on the /signup page: 
> * I want to enter my information on the website's sign up form and choose a username and password.
> * This is to access the site's full functionality .
* When I attempt to sign up using invalid data:
> * I want the form page to alert me of which fields contained errors/incorrect data.
> * I want the site to store my data so that I may re-enter valid data.

**Log In**

* I want to be able to log into the site via credentials made on the sign up page via a log-in form.
* When I'm on the /login page:
> * I want to enter my credentials on a login form.
* When I enter invalid data on the signup form:
> * I want the site to alert me of which fields contained errors/invalid data.

**Demo User**

* As a new user on the site, I would like a button to simulate the sign up process to allow me to view the functionality and features of the site without an account.

**Log Out**

* As an authenticated user, I want to log out using a logout button on the navigation bar.


# Shops:

**Create Shops:**

* As a logged in user, I want to be able to create a new shop on the website. The shop name and description will be available for users to input.

**View Shops:**

* While on the /shops/:shopsId page, I want to be able to see any items on the shop page.

**Update Shops:**

* I want to be able to update the shops information such as the shop name and description.
> * Only a user who owns the shop will see the update functionality on the /shops/:shopId page.

**Delete Shops:**

* I want to be able to delete shops from the website via the /shops/:shopId page.
> * Only a user who owns the shop will see the delete functionality on the /shops/:shopId page.

# Reviews:

**Create Review:**

* As an authenticated user, I want to be able to post a review of an item.
* While on the /reviews page, I want to be able to give a rating and review of an item.

**Viewing Reviews:**

* Any user (whether logged in or not) can view an item's reviews on the /listings/:listingId.

**Updating Reviews:**

* As the author of a review, I want to be able to update my review of an item from the /listings/listingId page.
> * If the current logged-in user did not write the review, the update form will not be available.

**Deleting Reviews:**

* As the author of a review I want to be able to delete my review of an item from the /listings/listingId page .
* If the current logged-in user did not write the review, the delete functionality will not be available.

# Listings

**Create Listing:**

* As a Logged-in user I want to create an item to list from my shop.

**Viewing Listings:**

* As a Logged-in user I want to view the available listings of any shop, regardless of login.

**Update Listings:**

* As a Logged-in user I want to update an item to list from my shop.

**Delete Listing:**

* As a Logged-in user I want to delete the listings from /listings/listingId page if it belongs to my shop and account.
> * Only a user who owns the shop will have the option to delete a listing on the /listing/listingId page
