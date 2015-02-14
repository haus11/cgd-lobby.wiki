### Global Policies

#####isSocket

Rejects all non socket requests

### Game Policies

#####isParticipating

Checks if requesting socket has a session value for serverID and userID (if its joined to a game).

#####isMaster

Rejects request if socket is not a game master.