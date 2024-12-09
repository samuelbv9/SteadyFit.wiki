## Get Goal
Returns a user’s goal for the upcoming week in a certain game. ([link to code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L18C1-L66C39))

If the game is using the adaptive algorithm, this goal will be based on their ELO score. Each user has a score that reflects their skill level in comparison to other users based on previous performance, and this is used to calculate their probability of completing a certain exercise. The ELO score is used to determine exactly what exercise the user should be assigned for that particular week.

If the game is using manual goals, this will return the value that the game creator set when the game was initially created.

The return value is an exact goal for the user; for example, in a running game, the goal would show how many miles the user should aim to run that week in a certain number of sessions.

Endpoint: `GET /goal/`

Request Parameters:
|    Key        |     Type      |   Description |
| ------------- | ------------- | ------------- |
| user_id       | string        | current user  |
| game_id       | string        | current game  |

Response Codes:
200 OK - Success
400 Bad Request - Invalid Parameters

Returns:
|    Key        |    Location   |     Type      |   Description                            |
| ------------- | ------------- | ------------- | ---------------------------------------- |
| exerciseType | JSON          | string        | type of exercise in current game         |
| currentDistance      | JSON          | float       | distance for exercise (running miles, etc.) so far this week |
| currentFrequency      | JSON          | integer       | frequency for exercise (sessions per week) so far this week |
| expectedDistance      | JSON          | float       | distance for exercise for the entire game |
| expectedFrequency      | JSON          | float       | frequency for exercise for the entire game  |
| weekDistanceGoal      | JSON          | float       | distance goal for this week |
| weekFrequencyGoal      | JSON          | integer       | frequency goal for this week |


## Users API
These endpoints handle creation and retrieval of information related to users in the app.

- Create user (POST /create_user/): This endpoint creates a new user by getting the user's information from the frontend and pushing to our PostgreSQL database, then initializes their ELO scores. On the frontend, Firebase is used to create an account linked to an existing email, which also helps ensure the security of our app. Specifically, our database stores a UUID and email for each user. [(link to code)](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L774C1-L811C1)
- Get user details (GET /user_details/: This endpoint retrieves a particular user's email from the database, given their associated UUID. [(link to code)](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L68C1-L97C23)

## Get Past Games (GET /past_games/)
This endpoint will return all past games associated with a specific user in chronological order. On the frontend, this is used to display the games that the user has participated in on their profile page. [(link to code)](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L114C1-L165C48)

## Get Active Games (GET /active_games/)
This endpoint is used to display all active games for a specific user, as these are displayed on the dashboard. The server will fetch all active games and display them in chronological order. [(link to code)](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L168C1-L226C50)

## View a Current Game (GET /game_details/)
This endpoint returns information related to a particular game, given the game code. The response from this includes frequency/distance goals associated with the game, the start date and duration, progress in game overall/current week, and all data related to each participant. [(link to code)](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L229C1-L333C39)

## Create New Game (POST /create_game/)
This endpoint is responsible for creating a new SteadyFit game in the database. When a game is created, the goal, exercise type, duration, bet size, and members are sent with the request. The creator of the game can also select if they want to use adaptive goals or manually set goals, which will determine if participants' goals change each week. Additionally, the creator of the game sets their personal location for swimming and strength training, which will be used to verify workout completion. Location is stored in the form of coordinates. ([link to code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L337C1-L406C23))

## Join a Game (POST /join_game/)
This endpoint adds a user to an existing game in the database. The user must enter the game code and is then added to the betting pool. They then set their location for swimming and strength training, which will be used to verify workout completion. Location is stored in the form of coordinates. [(link to code)](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L409C1-L484C23)

## Update Goal Status (GET /goal_status/)
This endpoint is called when a user marks a goal as completed, and it is based on a specific user's participation in a specific game. It updates the user’s status for the week and returns their expected and completed goals. [(link to code)](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L636C1-L683C7)

## Get Bet Details (GET /bet_details/)
This endpoint shows the overall status of bets in the game at the end of each week. It returns how much all users in the game are owed for the current week and for the entire game, specifying their gain, loss, and total balance. ([link to code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L687C1-L729C56))

## Get Personal Bet Details (GET /personal_bet_details/)
This endpoint shows the status of bets in the game at the end of each week for a particular user. It returns how much that specific user is owed for the current week and for the entire game, specifying their gain, loss, and total balance. ([link to code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L732C1-L771C39))

## Add Workout (POST /add_workout/)
This endpoint adds a new workout to a user's participation in a certain game. The request must include both the user ID and game code, along with information about the workout that was completed, such as distance and duration. For swimming and strength training workouts, the request must also include the latitude and longitude of the user's location. To verify what was added, the response includes the activity type and workout completion data. ([link to code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L487-L587))

## Get last upload (GET /last_upload/)
This endpoint returns the last time that a workout was uploaded for a certain user to a particular game. This is used on the frontend to check when the last workout was uploaded to ensure that, when a user tries to add a new workout, a past workout is not counted twice. ([link to code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L590-L633))

## Get Activity Type (GET /activity_type/)
This endpoint fetches the type of exercise for a particular game. This is used to determine what units should be shown and what type of verification (Apple Health or location) is necessary. ([link to code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L812C1-L839C7))

## Initialize Elo (POST /initialize_elo/)
This API takes in a boolean to determine if the request came from the Apple Health process or quiz if it came from Apple Health it takes in the VO2 max and resting heart rate to initialize the elo score. If it comes from the quiz it takes in the quiz score to initialize the elo rating score.
([link to code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L1106-L1172))

# Platform Sub-Systems and Third Party

## Firebase

We use Firebase for account creation as well as managing login and logout app states. The user needs to provide an email and password in order to sign up. 

Login Code: [here](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/ViewModels/LoginViewModel.swift#L16-L69)

Register Code (Also creating user in our own db): [here](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/ViewModels/RegisterViewModel.swift#L15-L117)

## HealthKit

We use Apple's HealthKit to verify a user's completion of a workout by tracking data specific to the workout type, such as steps for running or yards for swimming. More details about how we use HealthKit can be found [here](https://github.com/samuelbv9/SteadyFit/wiki/Model-and-Engine#healthkit-integration) ([link to code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/SteadyFit/ViewModels/HealthStore.swift#L10-L178))

## CoreLocation

On the frontend, we use CoreLocation to convert an address entered by a user to the latitude and longitude associated with that location. These values are then used to make a request to the backend to store the coordinates along with the user's participation in a specific game. ([link to code — postGame](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/SteadyFit/Game.swift#L294-L317)) ([link to code — joinGame](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/SteadyFit/Game.swift#L215-L239))

## geopy

On the backend, we use geopy to determine the user's distance from their chosen location for swimming and strength training games. Since the user's location is stored as coordinates, we added this to increase the range in which users can mark the workout as completed to 200m. ([link to code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L535-L551))