## Get Goal
Returns a user’s goal for the upcoming week in a certain game.

If the game is using the adaptive algorithm, this goal will be based on their ELO score. Each user has a score that reflects their skill level in comparison to other users based on previous performance, and this is used to calculate their probability of completing a certain exercise. This probability is then used to determine what exercise the user should be assigned for that particular week.

If the game is using manual goals, this will return the value that the game manager set when the game was initially created.

The return value is an exact goal for the user; for example, in a running game, the goal would show how many miles the user should aim to run that week in a certain number of sessions.

Endpoint: `GET /goal/`

Request Parameters:
|    Key        |     Type      |   Description |
| ------------- | ------------- | ------------- |
| user_id       | UUID          | current user  |
| game_id       | UUID          | current game  |

Response Codes:
200 OK - Success
400 Bad Request - Invalid Parameters

Returns:
|    Key        |    Location   |     Type      |   Description                            |
| ------------- | ------------- | ------------- | ---------------------------------------- |
| exercise_type | JSON          | string        | type of exercise in current game         |
| num_sessions  | JSON          | integer       | how many times the user should exercise  |
| goal_details  | JSON          | list          | details for exercise in each session     |


# Users API
These endpoints update and retrieve data from the Users collection in our database. The Users API handles:
* account creation [(link to code)](PUTLINKHERE)
* account updates [(link to code)](PUTLINKHERE)
* session authentication [(link to code)](PUTLINKHERE)
* user profile retrieval [(link to code)](PUTLINKHERE)
(links to come)