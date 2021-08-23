# Users
### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
* As a Demo user I have all the functionality that a logged-in user has.

### Log Out

* As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the login page.

# Images

### Post an image

* As a logged-in user, I want to be able to post a new image. 
  * When I'm on the `/images/new` page:
    * I can create and post a new image.
    * the image can include a caption.

### View images

* As a logged-in user, I can view the most recent posted images on the home page.
* As a logged-out, I cannot view anything until I log-in or sign-up.

### Update your images 

* As a logged-in user, I can edit and update my images from its page.
  * When I am on the `/image/:id` page:
    * I can click "Edit" to make permanent changes to the image.

### Delete an image

* As a logged-in user, I can delete my images by clicking the Delete button from its page.
  * When I'm on the `/products/:id` page:
    * I can click on "Delete" to permanently delete an image.

# Likes

### like an image

* When I'm on the `/shopping-cart` page:
  * As a LI user I want to be able to see all my items with their quantities and their prices.
  * As a LI user I want to be able to see the subtotal and purchase button at the bottom of the page.
  * I can get to my shopping cart page from the nav bar

### View likes on an image

* When I'm on the `/shopping-cart` page:
  * As a LI user I want to be able to update the quantity of each item in my cart.  
* As a LI user I want to be able to add items to my cart from the product page.

### Delete a like on an image

* When I'm on the `/shopping-cart` page:
 * As a LI user I want to be able to delete items from my cart.

# Commenting

### Post a comment on an image 

* When I'm on the `/products/:id` page:
  * As a LI user I want to be able to leave a review on the product page of products I've purchased.

### View comments associated to an image

* When I'm on the `/products/:id` page:
  * As a LI _or_ LO user I want to be able to view the reviews on a product page.

### Update your comments

* When I'm on the `/product/:id` page:
  * As a LI user I want to be able to edit my review.
    * I can click the "Edit" button next to my review and edit it.

### Delete a comment

* When I'm on the `/product/:id` page:
  * As a LI user I want to be able to delete my review.
    * By clicking the "Delete" button next to my review I can delete the review.

# Following % Photo feed

* As a LO _or_ LI user I can use the search bar to find products by name.
  * I want to be able to search a product by name and have the search return any products that match my input.

# Bonus: 

### Direct messaging

### Hashtags