#### GET /games

**Policies:** `isSocket`

**Expects:** `nothing`

**Returns:** `[]`

**Description:** Array of open, non started and non finished games


***


#### POST /game

**Policies:** `isSocket`

**Expects:** 
* secret `string` Modulschlüssel - Zuständig für Modulzuordnung (Apple Market, Entry&Exit)
* name `string` Servername

**Payload Example:** `{"secret":"TheModuleKey", "name":"Testserver #5"}`