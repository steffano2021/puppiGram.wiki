
# Sign Up Functionality
### User Story
As a User, I want to create an account so I can use the website.
### Acceptance Criteria
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created.
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in.


# Login Functionality
### User Story
As a User, I want to login with my previously created account so I can use the website.
### Acceptance Criteria
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form.
- [ ] After filling out the form with username and password and clicking a Login button the user is
logged in.
- [ ] A message is displayed to the user indicating that the user has successfully logged in
(optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in
the navigation bar.


# Demo Login Functionality Complete
### User Story
As a Project Manager, I can use a Demo Account so that I can use the application without
having to use the signup form.
### Acceptance Criteria
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login” (only
when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a
previously created account for testing) without the need to fill out the signup/login form.
- [ ] The user is redirected as if they successfully completed the Log In form.


# Auth Styling Complete
### User Story
As a User, I would like to see at least basic styling on the signup and login forms so that the
application doesn’t appear too similarly to the default application provided.
**NOTE**: Specific style choices are up to you. But use common sense given your time, ability
and wireframes.
### Acceptance Criteria
- [ ] Sign up and Login forms have been styled appropriately.


# Logout Functionality Complete
### User Story
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my
permission.
### Acceptance Criteria
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out.
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged
in
- [ ] The logged out user can log in with a separate account without issue.


# Error handling Complete
### User Story
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a
good experience when using my application.
### Acceptance Criteria
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login
fails.
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid.
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid.

# Images
### User Story
As a Logged in user, I want to post a new image so other Logged in users can view it.
### Acceptance Criteria
- [ ] the image appears on the home page.
- [ ] the image appears on the search page.
- [ ] the image appears on the logged in user's profile page.

### User Story
As a Logged in user, I want to view the most recent posted images on the home page.
### Acceptance Criteria
- [ ] images appears on the home page.
- [ ] the most recent images appears on the home page.
- [ ] cannot view anything until I log-in or sign-up.

### User Story
As a Logged in user, I want to edit and update my images so I can correct errors. 
### Acceptance Criteria
- [ ] cliking an image redirects to its details page and if the image belongs to the logged in user, an edit button appears.
- [ ] click "Edit" to make permanent changes to the image.
- [ ] the changes appear on the image soon as user hits submit.

### User Story
As a Logged in user, I want to delete my images by clicking the Delete button from its page. 
### Acceptance Criteria
- [ ] cliking an image redirects to its details page and if the image belongs to the logged in user, a delete button appears.
- [ ] click on "Delete" to permanently delete an image.
- [ ] the image is no longer on my profile or home page.
 
    
# Likes

### User Story
As a Logged in user, I want to like an image so other users can see my support.
### Acceptance Criteria
- [ ] like button underneath an image.
- [ ] a user cannot like their own image.
- [ ] the likes amount next to it increases by 1.

### User Story
As a Logged in user, I want to see how many likes an image has received. 
### Acceptance Criteria
- [ ] likes amount next to the like button.

### User Story
As a Logged in user, I want to unlike an image.
### Acceptance Criteria
- [ ] like button underneath an image, clicking it again removes my like.
- [ ] the likes amount next to it drops count by 1.


# Commenting

### User Story
As a Logged in user, I want to comment on the image below it so I can share my opinion.
### Acceptance Criteria
- [ ] click image to be redirected to its detail page.  
- [ ] an input comment box below the image. 

### User Story
As a Logged in user, I want to view comments associated to an image.
### Acceptance Criteria
- [ ] 2 most recent comments appear below the image on the home page.
- [ ] all comments appear on its details page. 

### User Story
As a Logged in user, I want to edit my comment if my thoughts have changed. 
### Acceptance Criteria
- [ ] on the image's detail page, a edit button appears next to my comments.
- [ ] click the "Edit" button next to my comment and edit it.

### User Story
As a Logged in user, I want to delete my comment.
### Acceptance Criteria
- [ ] on the image's detail page, a delete button appears next to my comments.
- [ ] click the "Delete" button next to my comment to remove it.


# Replace default README File
### User Story
As a Project Manager, I want to see a completed Readme file so that I can understand more
about your project.
### Acceptance Criteria
- [ ] Readme located at the root of your project has been updated with info from the wiki.

# Replace default favicon File
### User Story
As a Project Manager, I want to see an updated favicon so that I can easily identify your
application in a list of tabs.
### Acceptance Criteria
- [ ] Favicon has been updated from the default icon provided by the project starter.

# Create About Links on the Home Page
### User Story
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective
hiring managers can learn more about me after looking at my project.
### Acceptance Criteria
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your
application

# Deploy for the first time
### User Story
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy
changes consistently.
### Acceptance Criteria
- [ ] The cloned starter app has been deployed to Heroku.


# Bonus:
### Following
  * As a logged-in user, I can follow other users by clicking follow on their profile page.

### Unfollowing
  * As a logged-in user, I can unfollow other users by clicking unfollow on their profile page.

### Feed
  * As a logged-in user, I can see only images people I am following have posted. 

