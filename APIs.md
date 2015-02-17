##Game API

###Information

**Global Policies:** [isSocket](https://github.com/haus11/cgd-lobby/wiki/Policies#issocket)

###Routes

#### GET /games

Policies: `none`

Expects: `none`

Returns: `[]` [Game](https://github.com/haus11/cgd-lobby/wiki/Models#game-model)

**Description:** Returns an array of open, non started and non finished games. A request automatically subscribes the socket to [game create events](https://github.com/haus11/cgd-lobby/wiki/Events#game).

Payload Example: `none`

#### POST /game

Policies: [isSocket](https://github.com/haus11/cgd-lobby/wiki/Policies#issocket)

Expects:
* secret `string` module key for assignment (Apple Market, Entry&Exit)
* name `string` Servername
* (sessionMax) `number` defines maximum amount of sessions to play - Default: 3
* (playerMax) `number` defines maximum amount of player slots - Default: 20

Returns: `object` [Game](https://github.com/haus11/cgd-lobby/wiki/Models#game-model)

**Description:** Creates a game for a specific module (key for assignment) and returns the new game object. The socket which creates the game is automatically subscribed to the model for further events and is set as game master. Success emits [game create event](https://github.com/haus11/cgd-lobby/wiki/Events#game).

Payload Example: `{"secret":"TheModuleKey", "name":"Testserver #5"}`

#### PUT /game/:id/join

Policies: `none`

Expects:
* username `string` username for the player who wants to join

Returns: `object` [Game](https://github.com/haus11/cgd-lobby/wiki/Models#game-model)

**Description:** Adds a new user to an existing game. The socket which joins the game is automatically subscribed to the model for further events and is set as player. Success emits [player join event](https://github.com/haus11/cgd-lobby/wiki/Events#gameplayerjoined).

Payload Example: `{"username":"moehlone"}`

#### PUT /game/:id/leave

Policies: [isParticipating](https://github.com/haus11/cgd-lobby/wiki/Policies#isparticipating)

Expects: `none`

Returns: `object` [Game](https://github.com/haus11/cgd-lobby/wiki/Models#game-model)

**Description:** Removes a new user from an existing game. The socket which leaves the game is automatically unsubscribed to the model for further events. Success emits [player leave event](https://github.com/haus11/cgd-lobby/wiki/Events#gameplayerleaved).

Payload Example: `none`

#### PUT /game/:id

Policies: [isParticipating](https://github.com/haus11/cgd-lobby/wiki/Policies#isparticipating), [isMaster](https://github.com/haus11/cgd-lobby/wiki/Policies#ismaster)

Expects:
* (name) `string` change name
* (playerMax) `number` defines maximum amount of player slots

Returns: `object` [Game](https://github.com/haus11/cgd-lobby/wiki/Models#game-model)

**Description:** Updates specific game settings and returns the updated game model. Can only be done when game is not already started. Success can emit game [update](https://github.com/haus11/cgd-lobby/wiki/Events#game), [start](https://github.com/haus11/cgd-lobby/wiki/Events#gamestarted) or [finished](https://github.com/haus11/cgd-lobby/wiki/Events#gamefinished) event.

Payload Example: {"name":"changedName"}


#### PUT /game/:id/start

Policies: [isParticipating](https://github.com/haus11/cgd-lobby/wiki/Policies#isparticipating), [isMaster](https://github.com/haus11/cgd-lobby/wiki/Policies#ismaster)

Expects:
* nothing

Returns: `object` [Game](https://github.com/haus11/cgd-lobby/wiki/Models#game-model)

**Description:** Starts a specific game and returns the updated game model. Success can emit game [start](https://github.com/haus11/cgd-lobby/wiki/Events#gamestarted) event.

Payload Example: `none`


#### PUT /game/:id/finish

Policies: [isParticipating](https://github.com/haus11/cgd-lobby/wiki/Policies#isparticipating), [isMaster](https://github.com/haus11/cgd-lobby/wiki/Policies#ismaster)

Expects:
* nothing

Returns: `object` [Game](https://github.com/haus11/cgd-lobby/wiki/Models#game-model)

**Description:** Finishes a specific game and returns the updated game model. Success can emit game [finished](https://github.com/haus11/cgd-lobby/wiki/Events#gamefinished) event.

Payload Example: `none`

#### DELETE /game/:id

Policies: [isParticipating](https://github.com/haus11/cgd-lobby/wiki/Policies#isparticipating), [isMaster](https://github.com/haus11/cgd-lobby/wiki/Policies#ismaster)

Expects: `none`

Returns: `object` [Game](https://github.com/haus11/cgd-lobby/wiki/Models#game-model)

**Description:** Sets deleted flag to true and returns destroyed game. Success emits [game destroy event](https://github.com/haus11/cgd-lobby/wiki/Events#game).

Payload Example: `none`