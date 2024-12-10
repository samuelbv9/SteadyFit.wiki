# Story Map
![Story Map](https://github.com/samuelbv9/SteadyFit/blob/main/image/Stiry_Map.png?raw=true)
## Engine Architecture
<img width="1264" alt="Screenshot 2024-12-08 at 6 23 40 PM" src="https://github.com/user-attachments/assets/b2e2de20-8741-4db7-9945-f37d3ba24c23">


### Adaptive Algorithm

#### Overview

The Adaptive Elo Algorithm creates a rating system that tracks and adjusts difficulty scores for tasks with multiple adjustable settings, automatically learning which combinations are harder or easier based on how well people perform at them. This allows for precise difficulty assessments of complex challenges where multiple factors contribute to the overall rating, such as distance and elevation in running challenges, or distance and time targets in swimming challenges.

At the core of the Adaptive Elo Algorithm is the Challenge class, which manages ELO ratings across multiple dimensions and provides key functionality for comparing performances and finding appropriate challenges.

#### Implementation Details

The Challenge constructor takes a name parameter to identify the challenge, a dictionary of variables mapping names to their possible values, and an optional initial ELO rating that defaults to 1200.

```python
class Challenge:
    def __init__(self, name: str, vars: Dict[str, List[float]], inital_elo: int = 1200):
        ...
```

The constructor performs two essential operations. First, it creates a limits dictionary that stores the minimum and maximum allowed values for each variable, enabling validation of interpolated values later. Second, it generates a complete map of all possible value combinations using Python's product function, assigning each combination the initial ELO rating.

[[link to code]](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/adaptive/elo.py#L8C1-L17C48)

This design approach was chosen for three key reasons. The pre-computation of all combinations enables fast lookups when exact matches are needed. Storing the minimum and maximum limits allows for proper validation of interpolated values. Most importantly, having a complete value space enables accurate interpolation between known points when calculating ratings for values that fall between the discrete points.

The `compare_elo` method handles the comparison between a player's performance and a challenge, implementing the crux of our ELO rating update system. Here's how it works:

```python
class Challenge:
    def compare_elo(
        self, player_elo: float, challenge_values: Tuple, outcome: float
    ) -> Tuple[float, float]:
        ...
```
[[link to entire method]](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/adaptive/elo.py#L130C1-L215C48)

The method first validates that the challenge values fall within allowed ranges. If the challenge exactly matches a known combination in the ELO database, it performs a simple ELO update using the standard formula and returns the new ratings. [[link to relevant code]](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/adaptive/elo.py#L138C1-L145C53)

For challenges that don't exactly match known values, the method performs multi-dimensional interpolation. For each dimension, it identifies the nearest lower and upper bounds from the known values. For example, if a player runs 7.5km but the system only knows ratings for 5km and 10km, these become the bounds for interpolation. [[link to relevant code]](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/adaptive/elo.py#L152C1-L166C53)

The system calculates interpolation weights using linear interpolation in each dimension. The weight for each known point is determined by its relative distance to the target value, with closer points having higher weights. This ensures smooth transitions between known ratings. [[link to relevant code]](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/adaptive/elo.py#L168C1-L194C35)

The method then: calculates an interpolated ELO rating for the challenge using weighted averages, updates the player's ELO based on their performance against this interpolated rating, distributes the rating changes back to the known points proportionally to their weights. [[link to relevant code]](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/adaptive/elo.py#L196C1-L215C48)

This approach was chosen because it provides smooth transitions between known ratings, preventing sudden jumps in difficulty. The multi-dimensional interpolation allows the system to handle complex challenges with multiple variables while maintaining accuracy.

The `get_nearest_challenges` method provides a way to match players with appropriately challenging activities. It takes a target ELO rating and returns a sorted list of challenges based on how closely their difficulty matches that rating.

```python
class Challenge:
    def get_nearest_challenges(self, rating: float) -> List[tuple]:
        ...
```

The method works in two steps. First, it creates a list of tuples containing: the absolute difference between the target rating and each challenge's rating, the challenge's ELO rating, and the challenge's parameter values (like distance and elevation). The method then sorts these challenges by their rating difference and returns them as (rating, parameters) pairs, with the closest matches first in the list.

[[link to code]](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/adaptive/elo.py#L19C1-L26C69)

The Challenge class implements data persistence through CSV serialization and deserialization to maintain challenge states across sessions.

The `serialize_challenge_to_csv` function saves a Challenge object's state to a CSV file in three distinct sections.

```python
def serialize_challenge_to_csv(challenge: Challenge, filename: str):
    ...
```

The first row contains the challenge name identifier. The second row stores all variables and their range of possible values. The third row stores all combination-rating pairs.

[[link to code]](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/adaptive/elo.py#L222C1-L240C55)

The `deserialize_challenge_from_csv` function reconstructs a Challenge object from a CSV file by inverting the process described above.

```python
def deserialize_challenge_from_csv(filename: str) -> Challenge:
    ...
```
[[link to code]](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/adaptive/elo.py#L243C1-L270C25)

#### Application Details

The Django backend has an endpoint that is called as necessary to perform relevant updates on the database. The purpose of this endpoint is to update game-state data based on if a week of a specific challenge has passed. Within this endpoint our adaptive functions are used several times.

The first usage creates a game [[code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L951C1-L957C18)] if a game csv file is not found. The game is created from the default game parameters for our app which can be found [here](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L854C1-L900C2). If the game csv is found it deserializes the file into a challenge class.

The next usage bounds the user's challenge parameters to that of the games. It is not expected that the user's parameters will fall outside that of the games, but this is here for security purpose. [[code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L1008C1-L1010C18)]

Then the endpoint updates the user's Elo with the `compare_elo` method by plugging in the user's elo, the challenge parameters, and their success or failure of that challenge. [[code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L999-L1029)]

Then the user's challenge for the next week is updated using the `get_nearest_challenges` method. In this case we select the top challenge, but theoretically we could provide the user with a selection for their next week (instead of just for the first week). [[code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L1034C1-L1043C72)]

Now we save our updated Challenge class by serializing it to a csv. [[code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L1054C1-L1054C70)]

The described mechanism above enables the adaptive nature of our challenges by updating user skill level and providing them new challenges based on skill level on a week-by-week basis.

### Better Initial Elos

How can we provide new users with a better starting skill level so we can provide them better challenges? We answer this question with two approaches. Our first approach is a questionnaire which the user may fill out during their onboarding of the app. Our second approach is an Apple health assessment, which takes some measurements of the user's vitals like resting heart rate and VO2 max and uses these numbers to gauge their fitness level.

#### Health Questionnaire

The health questionnaire is quite simple. We provide the user with questions defined [here](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/adaptive/quiz.py#L5C1-L60C6). We then score the user's questionnaire by starting with the default Elo, and multiplying the user's score with the multiplier defined with the questions. The scoring function can be found [here](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/adaptive/quiz.py#L108C1-L133C30). 

#### Apple Health scoring

The InitEloAppleHealth function calculates an initial ELO rating by combining two key fitness metrics: VO2 max and resting heart rate. It first standardizes these inputs using z-scores, comparing them against population averages (33.35 for VO2 max and 65.5 for resting heart rate) and their respective standard deviations (3.77 and 7.7). The function then applies weights to these standardized scores, with VO2 max having a positive weight of 100 (higher values increase the ELO) and resting heart rate having a negative weight of 50 (lower values increase the ELO). These weighted scores are combined with a base ELO of 1200, resulting in a final rating that reflects the player's fitness level relative to the general population. The formula can be expressed as: ELO = 1200 + 100*(VO2max_zscore) - 50*(RH_zscore), where the z-scores represent how many standard deviations each metric is from its population mean.

[[code]](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/adaptive/applehealth.py#L3C1-L66C22)

This standardization approach using z-scores puts both VO2 max and resting heart rate on the same statistical playing field, regardless of their different measurement scales. The weighted formula (100 for VO2 max and -50 for heart rate) reflects the reality that VO2 max is a stronger indicator of fitness than resting heart rate, while the negative weight for heart rate correctly accounts for lower values being better.

#### Application

Our Django backend has an `initialize_elo` endpoint that handles two different methods of establishing a user's initial ELO rating: either through Apple Health metrics (VO2 max and resting heart rate) or through quiz answers. The function validates the incoming POST request data, calculates the appropriate ELO score using either `InitEloAppleHealth` or `evaluate_quiz` depending on the source, and then stores identical ELO scores for five different activity types (walking, running, swimming, cycling, and strength training) in the UserEloRatings database table.

[[code]](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L1106C1-L1172C59)

---

### HealthKit Integration

#### Overview

SteadyFit leverages Apple's HealthKit framework to access and share health and fitness data, providing a comprehensive and personalized experience for our users. This integration allows us to track progress in fitness challenges, ensure fair play, and provide accurate updates on user achievements.

#### Setup and Configuration

1. **Enable HealthKit Capability**

    In Xcode, select the project target and enable the HealthKit capability under Signing and Capabilities.
    Do not select the Clinical Health Records checkbox unless specifically needed.

2. **Create HealthKit Store**

    Initialize health store instance for the app [here](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/ViewModels/HealthStore.swift#L25-L30)

#### Requesting Authorization

We need to check that the user has given permission to use HealthKit and if not, request those permissions. For this app, we need permission to access user workouts. [here](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/ViewModels/HealthStore.swift#L33-L44)

#### Reading/Writing Workout Data

1. **Get Last Upload Date**
    Get the last time a workout was uploaded for a user in a specific game so we can only query for workouts that come after that date [here](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/ViewModels/HealthStore.swift#L46-L94)

2. **Get Relevant Workouts**
    We need to read the users workout data since last upload date and filter by the type of workout in the specific game such as running or swimming. We do this using a HealthKit query [here](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/ViewModels/HealthStore.swift#L129-L178)

3. **Upload to DB**
    Once we have our selection of workouts to upload we need to send them to our database to store the activity [here](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/ViewModels/HealthStore.swift#L180-L238)

#### Privacy and Security

- Only access data types that have been authorized by the user.
- Do not store health data outside of HealthKit unless absolutely necessary.
- Implement proper error handling for all HealthKit operations.

#### Conclusion

By integrating HealthKit, SteadyFit provides a seamless experience for users to track their fitness progress, participate in challenges, and maintain their privacy. This integration forms a crucial part of our app's engine, enabling accurate and fair gameplay in our fitness betting platform.

---

### Server and DB Implementation

#### SQL Database Setup

**Database Selection**
We use an SQL database (PostgreSQL) to store user, game, game participant, workout activity, and Elo score data.

**Table Structure**
- **Users Table**: Stores user profile information, including email and name.
- **Game Table**: Contains details about each game (type, goal, bet, etc.).
- **Game Participant Table**: Stores participants of each game, weekly & total progress, personal goal, balance, etc.
- **Activities Table**: Stores the data for every workout a user completes successfully.
- **Elo Table**: Stores the Elo scores of each different kind of workout for each user.
[Database Schema](https://github.com/samuelbv9/SteadyFit/blob/main/backend/steadyfit-schema1.sql)

**Database Optimization**
Indexing frequently queried columns, such as user and challenge IDs, improves query performance. Relationships between tables are established using primary and foreign keys.

**Backup Plan**
Regular automated backups are configured to ensure data safety and recovery in case of failure.

#### AWS EC2 Instance Setup

**Launching EC2 Instance**
We use an AWS EC2 instance to host the backend services. The instance type is selected based on expected user traffic.

**Backend Deployment**
The backend API, which handles app requests, is deployed on the EC2 instance. This API communicates with the SQL database and processes real-time data (user progress, challenge updates, etc.).

**Adaptive Suggestion Algorithm**
Our adaptive algorithm, which analyzes user data to provide personalized fitness suggestions also runs on the EC2 instance. It allows us to dynamically update recommendations based on user performance.

**Security Configuration**
- **Security Groups**: Configure security groups to allow specific traffic (e.g., HTTP, HTTPS, SSH) while keeping other ports secure.
- **SSL/TLS**: Ensure secure communication between the app, backend, and database by enabling SSL/TLS encryption.

---

### Database Queries In API Endpoints

#### General Queries

#### App to Backend
To populate and read from our database, we have several endpoints that perform different queries. 
Our create game and join game endpoints receive information from our frontend to insert games and participants into our database. 

[create game frontend ](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/Game.swift#L320-L380)

[create game backend](https://github.com/samuelbv9/SteadyFit/blob/main/backend/app/views.py#L370-L382)

[join game frontend](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/Game.swift#L241-L291)

[join game backend](https://github.com/samuelbv9/SteadyFit/blob/main/backend/app/views.py#L429-L477)

Our add_workout() endpoint receives workout data from the front end to populate our activities table as well as to update user weekly and total progress. 

[workout data frontend to backend](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/ViewModels/HealthStore.swift#L180-L238)

[adding workout data to database](https://github.com/samuelbv9/SteadyFit/blob/main/backend/app/views.py#L556-L567)



#### Backend to App
To display information to our users, we created several endpoints that query our database for various information. 

Our goal() endpoint queries the database for all of the necessary data so the frontend can display the user's weekly and total progress in their game.

[goal stats backend](https://github.com/samuelbv9/SteadyFit/blob/main/backend/app/views.py#L46-L62)

[display goal stats frontend](https://github.com/samuelbv9/SteadyFit/blob/4f1b09255af4296a9be637e80238b7b2e7780efa/SteadyFit/Views/ActiveGameView.swift#L154-L198)

[display goal stats frontend](https://github.com/samuelbv9/SteadyFit/blob/4f1b09255af4296a9be637e80238b7b2e7780efa/SteadyFit/ViewModels/ActiveGameViewModel.swift#L18-L39)

Our personal_bet_details() endpoint returns a user's financial standing in a game. 

[display balance for active game](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/Views/ActiveGameView.swift#L377C1-L425C34)

[display balance for completed game](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/Views/GameCompletedView.swift#L151-L198)

[front end call to API](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/ViewModels/ActiveGameViewModel.swift#L53-L86)

[API implementation](https://github.com/samuelbv9/SteadyFit/blob/a427e0ef5ee7d7d6acb0e2ee5176eca4a2be9566/backend/app/views.py#L758-L769)

Our past_games() and active_games() endpoints return the past and active games for a given user. 

[Display active games](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/Game.swift#L46-L90)

[Display active games](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/Views/HomeView.swift#L18-L57)

[Active games API implementation](https://github.com/samuelbv9/SteadyFit/blob/a427e0ef5ee7d7d6acb0e2ee5176eca4a2be9566/backend/app/views.py#L201-L224)

[Display past games](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/Game.swift#L110-L152)

[Display past games](https://github.com/samuelbv9/SteadyFit/blob/main/SteadyFit/Views/ProfileView.swift#L16-L57)

[Past games API implementation](https://github.com/samuelbv9/SteadyFit/blob/a427e0ef5ee7d7d6acb0e2ee5176eca4a2be9566/backend/app/views.py#L141-L163)



#### Updating Database
Our backend performs updates on our database for two reasons. When a user adds a workout through the app, the add_workout() endpoint will be called. This endpoint verifies the location information about the workout; if the location is verified, this endpoint will query the database to update the user's progress for the current week and their progress to their overall goal. These updates are used later for determining if a user is a winner or a loser for a given week. 

[Location verification and user progress update](https://github.com/samuelbv9/SteadyFit/blob/main/backend/app/views.py#L534-L567)

The next type of update our backend performs are weekly updates. If a week has passed since a game's last update, this function will reset the weekly progress for all participants, split the bets of the losers for that week among the winners for that week, and calculate each participant's new elo score based on their performance for that week. If a week has passed and the game was set to adaptive during its creation, this function will use the performance of each participant for that week to update their goal. Lastly, if the number of weeks that have passed exceeds the duration of the game, this function will deactivate the game. 

[Reset user weekly stats](https://github.com/samuelbv9/SteadyFit/blob/main/backend/app/views.py#L1045-L1051)

[Split loser's bets among winners](https://github.com/samuelbv9/SteadyFit/blob/main/backend/app/views.py#L1059-L1089)

[Update user's elo score](https://github.com/samuelbv9/SteadyFit/blob/main/backend/app/views.py#L999-L1029)

[Update user's goal](https://github.com/samuelbv9/SteadyFit/blob/main/backend/app/views.py#L1032-L1043)

[Deactivate game](https://github.com/samuelbv9/SteadyFit/blob/main/backend/app/views.py#L1091-L1098)



---

### Location Verification

#### Overview

Location verification is used to confirm that users have completed their workout; specifically, this feature applies to workout types that occur at a specific location, like strength training, rather than workouts that track distance, like running. Overall, this form of verification ensures fair play, increasing user confidence in their games and the app as a whole.

#### App to Backend

For each strength training or swimming game, the user is required to type in an address where they plan to complete their workouts. Internally, the app converts the address to a set of coordinates, which are then passed to the create_game endpoint if the user is creating a new game or the join_game endpoint if the user is joining an existing game. In the backend, these values are then stored in the GameParticipants table in the database to ensure that they are associated with the user in a particular game. 

[create_game code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/SteadyFit/Game.swift#L294-L317)

[join_game code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/SteadyFit/Game.swift#L215-L239)

Then, when a user tries to upload and verify a new workout, the app fetches the user's location. This is passed to the add_workout endpoint, which determines if the workout was successfully completed or not.

[upload workout code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/SteadyFit/Views/GameCard.swift#L90-L140)

#### Backend to App

Location data is fetched from the backend when the user tries to upload and verify a new workout. The frontend sends the request discussed above, which includes the latitude and longitude of the user's current location. Then, on the backend, the user's expected location for that game is fetched from the database and compared with the input location. Using the geopy library, the app allows for a 200m margin of error in case the user is slightly further from the exact coordinates that were stored. Finally, the frontend receives a response that indicates if the workout was successfully added or not.

[add_workout code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L535-L551)


---