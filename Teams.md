# Teams
```
type Team struct {
	gorm.Model
	Name       string `json:"name"`
	BracketID  string `json:"bracketid"`
	Index      int    `json:"index"`
	Round      int    `json:"round"`
	Position   int    `json:"position"`
	Eliminated bool   `json:"eliminated"`
}
```

##  Team Struct
  * Name
    * Name of the team
  * BracketID
    * UUID of the Bracket 
  * Index
    * Index of the team in the Bracket's Array
  * Round
    * The current round the team is in
  * Position
    * The position the team currently is in the round
  * Eliminated
    * Flags if the team is eliminated from the tournament
###  Team Functions
  * GetAllTeams
    * Gets all of the teams in the specified bracket
    * Route: "/users/{username}/{bracketid}/teams"
  * AddTeam
    * Adds a team to the specified bracket if there's enough space, else returns a bad request error
    * Route: "/users/{username}/{bracketid}/teams"
    * Requires team being added to be encoded in the request body in the structure described above
  * GetTeam
    * Returns a team from a specified bracket based on its index as a JSON string, or returns a 404 error
    * Route: "/users/{username}/{bracketid}/teams/{index}"
  * UpdateTeam
    * Updates the team from the specified bracket based on its index, and returns the updated team
    * Route: "/users/{username}/{bracketid}/teams/{index}"
    * Updated info must be encoded in the format of a team as described above
  * DeleteTeam
    * Deletes the team from the specified bracket based on its index
    * Route: "/users/{username}/{bracketid}/teams/{index}"