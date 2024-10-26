## Get Goal
Returns a user’s goal for the upcoming week in a certain game. ([link to code](https://github.com/samuelbv9/SteadyFit/blob/a261b5bad0a2ae922587cd0119b1ef3a28619c42/backend/app/views.py#L8))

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
| distance      | JSON          | integer       | distance for exercise (running miles, etc.)  |

## Users API
These endpoints update and retrieve data from the Users collection in our database. The Users API handles:
* account creation [(link to code)](PUTLINKHERE)
* account updates [(link to code)](PUTLINKHERE)
* session authentication [(link to code)](PUTLINKHERE)
* user profile retrieval [(link to code)](PUTLINKHERE)

## Get Past Games (GET /past_games/)
This endpoint will return past games associated with a specific user in chronological order. 

## Get Active Games (GET /active_games/)
This endpoint is used to display all active games for a specific user. The server will fetch all active games and display them in chronological order. 

## View a Current Game (GET /game_details/)
This endpoint returns information related to a particular game: game manager, list of participants, progress in game overall/current week, and participant progress/bets owed.

## Create New Game (POST /create_game/)
This endpoint is responsible for creating a new SteadyFit game in the database and setting the user who creates the game as the game’s manager. When a game is created, the goal, exercise type, duration, bet size, and members are sent with the request. The game manager can also select if they want to use adaptive goals or manually set goals. ([link to code](https://github.com/samuelbv9/SteadyFit/blob/a261b5bad0a2ae922587cd0119b1ef3a28619c42/backend/app/views.py#L76))

## Join a Game (POST /join_game/)
This endpoint adds a user to an existing game in the database. The user must be invited by the game manager to join and is then added to the betting pool.

## Update Goal Status (POST /goal_status/)
This endpoint is called when a user marks a goal as completed. It updates the user’s status for the week for all other participants in the game.

## Get Bet Details (GET /bet_details/)
This endpoint shows the overall status of bets in the game at the end of each week. It returns how much each user is owed for the current week and for the entire game. ([link to code](https://github.com/samuelbv9/SteadyFit/blob/a261b5bad0a2ae922587cd0119b1ef3a28619c42/backend/app/views.py#L142))