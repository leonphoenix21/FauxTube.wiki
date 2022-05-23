# Frontend Routes

User-facing routes

### Splash page

# /
This page displays the splash page. The login/sign-up button will take the user to login/sign-up page.

* GET /login
* GET /signUp

### /login
This page displays a form in which a user can log in.

### /signUp
This page displays a form in which a user can sign up.





# /login

* POST /application/login

Allows users to login, if they don't have an account can redirect to sign up page.





# /signUp

* POST /application/users

Allows users to sign up, if they already have an account can redirect to login up page.




# Videos
* GET /home
* GET /videos/:id
* POST /videos

### /videos/:id
Displays the current playing video for the user to watch with comments and displays other videos on the sidebar as well

# Comments

* POST /comments
### /vidoes/id
Logged in users have access to creating new comments and they will also be able to update and delete the comments as well as view the comments of other users 