###Information

**Global Policies:** `isSocket`

###Routes

#### GET /games

Policies: `none`

Expects: `none`

Returns: `[] (game)`

Description: `Returns an array of open, non started and non finished games. A request automatically subscribes the socket to game create events.`

#### POST /game

Policies: `isSocket`

Expects:
* secret `string` module key for assignment (Apple Market, Entry&Exit)
* name `string` Servername

Returns: `object (game)`

Description: `Creates a game for a specific module (key for assignment) and returns the new game object. The socket which creates the game is automatically subscribed to the model for further events and is set as game master.`

Payload Example: `{"secret":"TheModuleKey", "name":"Testserver #5"}`

#### PUT /game/:id/join

Policies: `none`

Expects:
* username `string` username for the player who wants to join

Returns: `object (game)`

Description: `Adds a new user to an existing game. The socket which joins the game is automatically subscribed to the model for further events and is set as player.`

Payload Example: `{"username":"moehlone"}`