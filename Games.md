##Game API

###Information

**Global Policies:** `isSocket`

###Routes

#### GET /games

Policies: `none`

Expects: `none`

Returns: `[] (game)`

Description: `Returns an array of open, non started and non finished games. A request automatically subscribes the socket to game create events.`

Payload Example: `none`

#### POST /game

Policies: `isSocket`

Expects:
* secret `string` module key for assignment (Apple Market, Entry&Exit)
* name `string` Servername
* (sessionMax) `number` defines maximum amount of sessions to play - Default: 3
* (playerMax) `number` defines maximum amount of player slots - Default: 20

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

#### PUT /game/:id/leave

Policies: `isParticipating`

Expects: `none`

Returns: `object (game)`

Description: `Removes a new user from an existing game. The socket which leaves the game is automatically unsubscribed to the model for further events.`

Payload Example: `none`

#### PUT /game/:id

Policies: `isParticipating`, `isMaster`

Expects:
* (started) `boolean` setting to true emits event to all subscribers, that game was started
* (finished) `boolean` setting to true emits event to all subscribers, that game was finished
* (sessionMax) `number` defines maximum amount of sessions to play
* (playerMax) `number` defines maximum amount of player slots

Returns: `object (game)`

Description: `Updates specific game settings and returns the updated game model`

Payload Example: {"started":true}

#### DELETE /game/:id

Policies: `isParticipating`, `isMaster`

Expects: `none`

Returns: `object (game)`

Description: `Sets deleted flag to true and returns destroyed game.`

Payload Example: `none`