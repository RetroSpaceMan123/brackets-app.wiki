```
type Bracket struct {
	gorm.Model
	Name      string `json:"name"`
	BracketID string `gorm:"unique" json:"bracketid"`
	UserID    string `json:"userid"`
	Size      int    `json:"size"`
	Matches   int    `json:"matches"`
	Teams     []Team `json:"teams"`
}
```

* Bracket Struct
  * Name
    * Name of the Bracket
  * BracketID
    * UUID of the Bracket 
  * UserID
    * UUID of the owner of the Bracket
  * Size
    * The ammount of teams
  * Matches
    * The ammount of matches the bracket will have
  * Teams
    * Teams competing in the bracket
* Bracket Functions
  * GetAllBrackets
    * Gets all of the brackets in the database
    * Route: "/brackets"
  * GetUserBracket
    * Gets all brackets the specified user owns
    * Route: "/users/{username}/brackets"
  * CreateBracket
    * Creates a bracket that's tied to a user id
    * Route "/users/{username}/brackets"
    * Requires a bracket as described above to be sent in the request body
  * GetBracket
    * Returns a bracket based on its bracket ID from the database as a JSON string, or returns a 404 error
    * Route: "/users/{username}/{bracketid}"
  * UpdateBracket
    * Updates the Bracket object in the database that has the same bracket ID, and returns the updated User object
    * Route: "/users/{username}/{bracketid}"
    * Requires parameters being changed to be encoded in the request body in the form of a bracket as described above
  * DeleteBracket
    * Deletes the bracket based on the specified bracket ID
    * Route: "/users/{username}/{bracketid}"
* Team Functions
  * GetAllTeams
    * Gets all of the teams in the specified bracket
    * Route: "/brackets/{bracketid}/teams"
  * AddTeam
    * Adds a team to the specified bracket if there's enough space, else returns a bad request error
    * Route: "/brackets/{bracketid}/teams"
  * GetTeam
    * Returns a team from a specified bracket based on its index as a JSON string, or returns a 404 error
    * Route: "/brackets/{bracketid}/teams/{index}"
  * UpdateTeam
    * Updates the team from the specified bracket based on its index, and returns the updated team
    * Route: "/brackets/{bracketid}/teams/{index}"
  * DeleteTeam
    * Deletes the team from the specified bracket based on its index
    * Route: "/brackets/{bracketid}/teams/{index}"