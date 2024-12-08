# Story Map
![Story Map](https://github.com/samuelbv9/SteadyFit/blob/main/image/Stiry_Map.png?raw=true)
## Engine Architecture
<img width="1146" alt="Screenshot 2024-12-08 at 4 01 19 PM" src="https://github.com/user-attachments/assets/47e49c4d-eb37-43ef-bb7c-f47103c82a40">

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

The Django backend has an endpoint that is called once a day. The purpose of this endpoint is to update game-state data based on if a week of a specific challenge has passed. Within this endpoint our adaptive functions are used several times.

The first usage creates a game [[code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L951C1-L957C18)] if a game csv file is not found. The game is created from the default game parameters for our app which can be found [here](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L854C1-L900C2). If the game csv is found it deserializes the file into a challenge class.

The next usage bounds the user's challenge parameters to that of the games. It is not expected that the user's parameters will fall outside that of the games, but this is here for security purpose. [[code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L1008C1-L1010C18)]

Then the endpoint updates the user's Elo with the `compare_elo` method by plugging in the user's elo, the challenge parameters, and their success or failure of that challenge. [[code](https://github.com/samuelbv9/SteadyFit/blob/3d6dbec3f4b2c40084bf2b96462743b40d6b1256/backend/app/views.py#L1017C1-L1021C18)]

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

    In Xcode, select the project and enable the HealthKit capability.
    Do not select the Clinical Health Records checkbox unless specifically needed.

2. **Create HealthKit Store**

    ```swift
    let healthStore = HKHealthStore()
    ```

3. **Check HealthKit Availability**

    ```swift
    if HKHealthStore.isHealthDataAvailable() { 
        // Proceed with HealthKit integration 
    } else { 
        // Handle unavailability 
    }
    ```

#### Requesting Authorization

We request permission to access specific types of health data relevant to our fitness challenges:

```swift
let typesToRead = Set([
    HKObjectType.quantityType(forIdentifier: .stepCount)!,
    HKObjectType.quantityType(forIdentifier: .distanceWalkingRunning)!,
    HKObjectType.workoutType()
])

let typesToShare = Set([
    HKObjectType.quantityType(forIdentifier: .stepCount)!,
    HKObjectType.quantityType(forIdentifier: .distanceWalkingRunning)!,
    HKObjectType.workoutType()
])

healthStore.requestAuthorization(toShare: typesToShare, read: typesToRead) { (success, error) in
    if success {
        // Authorization granted, proceed with data access
    } else {
        // Handle authorization failure
    }
}
```

#### Reading Health Data

**Sample Query for Step Count**

```swift
let stepType = HKQuantityType.quantityType(forIdentifier: .stepCount)!
let query = HKSampleQuery(sampleType: stepType, predicate: nil, limit: HKObjectQueryNoLimit, sortDescriptors: nil) { (query, results, error) in
    guard let samples = results as? [HKQuantitySample] else {
        // Handle error
        return
    }
    
    // Process step count data
}
healthStore.execute(query)
```

**Statistics Query for Total Distance**

```swift
let distanceType = HKQuantityType.quantityType(forIdentifier: .distanceWalkingRunning)!
let query = HKStatisticsQuery(quantityType: distanceType, quantitySamplePredicate: nil, options: .cumulativeSum) { (_, result, _) in
    guard let sum = result?.sumQuantity() else {
        // Handle error
        return
    }
    
    let totalDistance = sum.doubleValue(for: HKUnit.meter())
    // Use total distance for challenge progress
}
healthStore.execute(query)
```

#### Writing Workout Data

```swift
let workoutConfiguration = HKWorkoutConfiguration()
workoutConfiguration.activityType = .running
workoutConfiguration.locationType = .outdoor

let workout = HKWorkout(activityType: .running, start: startDate, end: endDate, duration: duration, totalEnergyBurned: nil, totalDistance: HKQuantity(unit: .meter(), doubleValue: distance), metadata: nil)

healthStore.save(workout) { (success, error) in
    if success {
        // Workout saved successfully
    } else {
        // Handle error
    }
}
```

#### Observing Changes

```swift
let query = HKObserverQuery(sampleType: stepType, predicate: nil) { (query, completionHandler, error) in
    if error == nil {
        // Fetch updated data and update UI
    }
    completionHandler()
}

healthStore.execute(query)

// Enable background delivery
healthStore.enableBackgroundDelivery(for: stepType, frequency: .immediate) { (success, error) in
    // Handle success or failure
}
```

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
We use an SQL database (PostgreSQL) to handle user data, challenges, bets, progress tracking, and leaderboards.

**Table Structure**
- **Users Table**: Stores user profile information, including Apple Health data integration.
- **Challenges Table**: Contains details about each challenge (type, goal, participants, etc.).
- **Bets Table**: Tracks wager amounts, participants, and outcomes.
- **Progress Table**: Stores weekly progress updates, image verification data, and geolocation.
- **Leaderboard Table**: Ranks users based on performance in each challenge.

**Database Optimization**
Indexing frequently queried columns, such as user and challenge IDs, improves query performance. Relationships between tables are established using primary and foreign keys.

**Backup Plan**
Regular automated backups are configured to ensure data safety and recovery in case of failure.

#### AWS EC2 Instance Setup

**Launching EC2 Instance**
We use an AWS EC2 instance to host the backend services and the adaptive suggestion algorithm. The instance type is selected based on expected user traffic.

**Backend Deployment**
The backend API, which handles app requests, is deployed on the EC2 instance. This API communicates with the SQL database and processes real-time data (user progress, challenge updates, etc.).

**Adaptive Suggestion Algorithm**
Our adaptive algorithm, which analyzes user data to provide personalized fitness suggestions, runs on the EC2 instance. It dynamically updates recommendations based on user performance.

**Security Configuration**
- **Security Groups**: Configure security groups to allow specific traffic (e.g., HTTP, HTTPS, SSH) while keeping other ports secure.
- **SSL/TLS**: Ensure secure communication between the app, backend, and database by enabling SSL/TLS encryption.

---

### Contacts/Photo Verification

**Image Verification Process**
SteadyFit uses image verification to ensure that users are completing their challenges honestly. Users can upload images as proof of their activity (e.g., gym workouts or running sessions). These images are processed and checked for authenticity through the app.

**Verification Technology**
- **Image Analysis**: SteadyFit integrates image recognition services Amazon Rekognition to verify uploaded photos. These tools help detect and confirm that the images match the context of the challenge (e.g., gym equipment, and running shoes).
- **Manual Review**: In cases, photos will be distributed to other users for verification. The group will then determine to approve the goal.

**Geolocation for Outdoor Activities**
For activities like running or cycling, SteadyFit utilizes geolocation verification. The app cross-references users' locations with the challenge's geographical requirements to ensure they are following the rules.

**Contacts for Accountability**
Contacts will be imported to find friends on the app to form groups. Groups will be used to maintain accountability as well as potentially verify each other's workouts. These contacts can be notified automatically if a user’s progress needs verification or if they are approaching a challenge deadline.

**Data Privacy**
All image data is encrypted and securely stored in compliance with privacy regulations. Users have full control over their data, and images are only used for verification purposes.
```
