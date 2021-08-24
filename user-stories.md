# Users

## Sign Up Functionality
### User Story
As a User, I want to create an account so I can use the website.
### Acceptance Criteria
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created.
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in.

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

* When I'm on the home or image page:
  * As a logged-in user, I can like an image.

### View likes on an image

* When I'm on the image or home page:
  * As a logged-in user, I can see who else has liked the image.

### Delete a like on an image

* When I'm on the image or home page:
 * As a logged-in user, I can unlike the image.

# Commenting

### Post a comment on an image 

* When I'm on the image or home page:
  * As a logged-in user, I can comment on the image below it.

### View comments associated to an image

* When I'm on the image or home page:
  * As a logged-in user, I can view mine and other comments people have left.

### Update your comments

* When I'm on the image or home page:
  * As a logged-in user, I cam edit my comments.
    * I can click the "Edit" button next to my comment and edit it.

### Delete a comment

* When I'm on the image or home page:
  * As a logged-in user, I can delete my comment.
    * By clicking the "Delete" button next to my comment.

# Following % Photo feed

### Following
  * As a logged-in user, I can follow other users by clicking follow on their profile page.

### Unfollowing
  * As a logged-in user, I can unfollow other users by clicking unfollow on their profile page.

### Feed
  * As a logged-in user, I can see only images people I am following have posted. 

## Replace default README File
### User Story
As a Project Manager, I want to see a completed Readme file so that I can understand more
about your project.
### Acceptance Criteria
- [ ] Readme located at the root of your project has been updated with info from the wiki.

## Replace default favicon File
### User Story
As a Project Manager, I want to see an updated favicon so that I can easily identify your
application in a list of tabs.
### Acceptance Criteria
- [ ] Favicon has been updated from the default icon provided by the project starter.

## Create About Links on the Home Page
### User Story
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective
hiring managers can learn more about me after looking at my project.
### Acceptance Criteria
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your
application

## Deploy for the first time
### User Story
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy
changes consistently.
### Acceptance Criteria
- [ ] The cloned starter app has been deployed to Heroku.

