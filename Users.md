### Users
 ```
 type User struct {
	gorm.Model
	Email    string `gorm:"unique" json:"email"`
        Username string `gorm:"unique" json:"username"`
	Password string `json:"password"`
	UUID     string `json:"uuid"`
    }
```
* User Struct
  * Username
    * Name Given by the user to identify themselves when logging in
  * Password
    * Hashed password used by the user to login
  * UUID
    * Unique 128 character ID given to a user to use for internal identification
* User Functions
  * GetAllUsers
    * Gets all of the users in the database
    * Route: "/users"
  * SignUp
    * Handles sign-up events, and creates a new user in the database
    * Route: "/users/signup"
  * SignIn
    * Handles sign-in events, and responds with an User object on succesful login
    * Route: "/users/signin"
  * GetUser
    * Returns an User based on its username from the database as a JSON string, or returns a 404 error
    * Route: "/users/{username}"
  * UpdateUser
    * Updates the User object in the database that has the same username, and returns the updated User object
    * Route: "/users/{username}"
  * DeleteUser
    * Deletes the user based on the specified username
    * Route: "/users/{username}"