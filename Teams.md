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

* Team Struct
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