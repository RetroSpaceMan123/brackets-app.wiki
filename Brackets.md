# Brackets

```
type Bracket struct {
	gorm.Model
	Name         string        `json:"name"`
	BracketID    string        `gorm:"unique" json:"bracketid"`
	UserID       string        `json:"userid"`
	Size         int           `json:"size"`
	Matches      int           `json:"matches"`
        Type         int           `json:"type"`
        Public       bool          `json:"public"`
	Edit         bool          `json:"edit"`
	AllowedUsers []AllowedUser `json:"allowedusers"`
	Teams        []Team        `json:"teams"`
}
```

##  Bracket Struct
  * Name
    * Name of the Bracket
  * BracketID
    * UUID of the Bracket 
  * UserID
    * UUID of the owner of the Bracket
  * Size
    * The amount of teams
  * Matches
    * The amount of matches the bracket will have
  * Type
    * The type of bracket that is being stored
      * 0 = Single Elimination
      * 1 = Double Elimination
      * 2 = Round Robin
  * Public
    * Whether the bracket is viewable by anybody.
  * Edit
    * Whether the bracket can be edited by users added to AllowedUsers.
  * AllowedUsers
    * Stores the user IDs of users that are allowed to edit a bracket.
  * Teams
    * Teams competing in the bracket
##  Bracket Functions
  * GetAllBrackets
    * Gets all of the brackets in the database
    * Route: "/brackets"
  * GetUserBrackets
    * Gets all brackets the specified user owns
    * Route: "/users/{userid}/brackets"
  * CreateBracket
    * Creates a bracket that's tied to a user id
    * Route "/users/{userid}/brackets"
    * Requires a bracket as described above to be sent in the request body
  * GetBracket
    * Returns a bracket based on its bracket ID from the database as a JSON string, or returns a 404 error
    * Route: "/users/{userid}/{bracketid}"
  * UpdateBracket
    * Updates the Bracket object in the database that has the same bracket ID, and returns the updated User object
    * Route: "/users/{userid}/{bracketid}"
    * Requires parameters being changed to be encoded in the request body in the form of a bracket as described above
  * DeleteBracket
    * Deletes the bracket based on the specified bracket ID
    * Route: "/users/{userid}/{bracketid}"