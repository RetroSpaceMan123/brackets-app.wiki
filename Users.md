# Users
 ```
 type User struct {
	gorm.Model
	Email    string `gorm:"unique" json:"email"`
    Username string `json:"username"`
	Password string `json:"password"`
	UserID   string `gorm:"unique" json:"userid"`
    Admin    bool   `json:"admin"`
    }
```
## User Struct
  * Email
    * Email given by the user to identify themselves when logging in
  * Username
    * Name given by the user
  * Password
    * Hashed password used by the user to login
  * UserID
    * Unique 36 character ID given to a user to use for internal identification
  * Admin
    * Indicates whether the user has admin permissions.
## User Functions
  * GetAllUsers
    * Gets all of the users in the database
    * Route: "/users"
  * SignUp
    * Handles sign-up events, and creates a new user in the database
    * Route: "/users/signup"
  * SignIn
    * Handles sign-in events, and responds with a User object on successful login
    * Route: "/users/signin"
  * GetUser
    * Returns an User based on its username from the database as a JSON string, or returns a 404 error
    * Route: "/users/{userid}"
  * UpdateUser
    * Updates the User object in the database that has the same username, and returns the updated User object
    * Route: "/users/{userid}"
  * DeleteUser
    * Deletes the user based on the specified username
    * Route: "/users/{userid}"
  * GoogleSignUp
    * Handles sign-up through Google, creates a new user in the database accordingly
    * Route: "/users/googlesignup"
  * GoogleSignIn
    * Handles sign-in through Google
    * Route: "/users/googlesignin"