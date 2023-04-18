# Sessions

```
type Session struct {
	gorm.Model
	UserID string    `json:"userid"`
	Token  string    `gorm:"primaryKey" json:"token"`
	Expiry time.Time `json:"expiry"`
}
```

##  Session Struct
  * UserID
    * UserID of the user affiliated with the session
  * Token
    * Unique session token
  * Expiry
    * The expiration time of the session

##  Session Functions
  * Logout
    * Deletes the user's current session, logging them out of the page
    * Route: "/users/logout"
  * Welcome
    * A debugging route used to test the functionality of user sessions
    * Route: "/welcome"
  * Refresh
    * Refreshes the user's session after it has expired
    * Route: "/users/refresh"