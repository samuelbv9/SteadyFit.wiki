# Story Map
![Story Map](https://github.com/samuelbv9/SteadyFit/blob/main/image/Stiry_Map.png?raw=true)
## Engine Architecture
<img width="1146" alt="Screenshot 2024-12-08 at 4 01 19 PM" src="https://github.com/user-attachments/assets/47e49c4d-eb37-43ef-bb7c-f47103c82a40">

### Adaptive Algorithm

#### Overview

SteadyFit employs an adaptive algorithm based on the Elo rating system to personalize fitness challenges and optimize workout routines. This system dynamically adjusts to user performance, ensuring that challenges remain engaging and effective over time. By applying the Elo model to fitness challenges, we create a system that accurately predicts a user's likelihood of success for any given workout, allowing for highly personalized and motivating fitness goals.

#### Key Features

- **Elo-based Rating System**: Estimates user fitness levels and challenge difficulties.
- **Linear Interpolation**: Allows for flexible challenge settings between predefined difficulty levels.
- **Bidirectional Conversion**: Translates between success rates, Elo ratings, and challenge parameters.
- **Scalable API Design**: Enables future algorithm improvements without disrupting the application.

#### Implementation Details

**Elo Model Adaptation**

The Elo model, originally developed for chess rankings, is adapted to fitness challenges. It provides a sophisticated method for estimating an individual's fitness level based on their performance history.

**Linear Interpolation**

To accommodate an infinite range of challenges:
  - Predefined difficulty ratings are set for discrete challenges (e.g., 1 mile, 1.5 miles, 2 miles).
  - Linear interpolation is used to calculate difficulty for challenges between these predefined points.

**Goal Setting**

The system can determine appropriate challenge parameters based on desired success rates:
  - Calculate Elo rating for desired success rate.
  - Translate Elo rating to specific challenge parameters (not specified how exactly this will work yet).

#### Future Considerations

While machine learning approaches were initially explored, the current implementation uses the Elo-based system with linear interpolation for its balance of simplicity, interpretability, and effectiveness. The API design allows for potential future integration of more sophisticated algorithms as more data becomes available and insights are gained over time.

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
