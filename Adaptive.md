# Multi-Dimensional ELO Rating System Documentation
## Overview
This system implements an ELO rating system that can handle challenges with multiple variables. It supports interpolation between discrete values and allows for serialization to CSV files for persistence.

## Core Classes and Functions
### Challenge Class
The main class for managing ELO ratings for multi-dimensional challenges.
#### Constructor
```python
Challenge(name: str, vars: Dict[str, List[float]], initial_elo: int = 1200)
```

* `name`: Name of the challenge
* `vars`: Dictionary mapping variable names to lists of possible values
* `initial_elo`: Starting ELO rating for all combinations (default: 1200)

#### Key Methods
```python
compare_elo(player_elo: float, challenge_values: Tuple, outcome: float) -> Tuple[float, float]
```
Compares a player's performance against a challenge and updates both ratings.
* `player_elo`: Current ELO rating of the player
* `challenge_values`: Tuple of values for each challenge dimension
* `outcome`: 1.0 for player win, 0.0 for loss
* Returns: `(new_player_elo, challenge_elo)`
```python
get_elo(challenge_values: Tuple) -> float
```
Gets the ELO rating for specific challenge values.
* `challenge_values`: Tuple of values for each challenge dimension
* Returns: ELO rating of specific challenge
```python
get_nearest_challenges(rating: float) -> List[tuple]
```
Finds challenges closest to a target rating.
* `rating`: Target ELO rating
* Returns: List of `(elo, challenge_values)` tuples, sorted by proximity

### Serialization Functions
```python
serialize_challenge_to_csv(challenge: Challenge, filename: str)
```
Saves a challenge to a CSV file.
```python
deserialize_challenge_from_csv(filename: str) -> Challenge
```
Loads a challenge from a CSV file.

## Simple Example

Creating a challenge

```python
from elo import Challenge, create_challenge, serialize_challenge_to_csv, deserialize_challenge_from_csv

# Create a running challenge with distance and elevation gain
running_challenge = create_challenge(
    "Running Challenge",
    {
        "distance": [5000, 10000, 21000],  # meters
        "elevation": [0, 100, 300, 500]    # meters

        # Players will be able to pick any challenge with a distance between 5000 and 21000 as well as any elevation between 0 and 500. 
        # Be fairly granular, as ELOs are linearly interpolated between items in the list. 
    }
)
```
Using the Challenge System
```python
# Example player starting at 1200 ELO
player_elo = 1200

# Player completes a 7.5km run with 200m elevation
new_player_elo, challenge_elo = running_challenge.compare_elo(
    player_elo=player_elo,
    challenge_values=(7500, 200),  # (distance, elevation). tuple order is set when challenge is created (see above, inside create_challenge(..."
    outcome=1.0  # Player succeeded
)

print(f"Player ELO changed from {player_elo} to {new_player_elo}")
print(f"Challenge difficulty rating: {challenge_elo}")

# Find similar difficulty challenges
similar_challenges = running_challenge.get_nearest_challenges(challenge_elo)
print("\nSimilar difficulty challenges:")
for elo, values in similar_challenges[:3]:
    print(f"Distance: {values[0]}m, Elevation: {values[1]}m (ELO: {elo:.1f})")
```
Saving and Loading Challenges
```python
# Save challenge state
serialize_challenge_to_csv(running_challenge, "running_challenge.csv")

# Load challenge state
loaded_challenge = deserialize_challenge_from_csv("running_challenge.csv")
```

## Advanced Example

This example implements a swimming challenge system that rates performances based on distance and target times. It helps swimmers track their progress and find appropriate challenges for their skill level.

Create or load the swimming challenge system

```python
from elo import Challenge, create_challenge, serialize_challenge_to_csv, deserialize_challenge_from_csv
import os
import math

if os.path.exists("swimming_challenge.csv"):
    swimming = deserialize_challenge_from_csv("swimming_challenge.csv")
else:
    # Initialize with common swimming distances (meters) and target times (seconds)
    swimming = create_challenge(
        "Swimming Challenge",
        {
            "distance": [50, 100, 200, 400, 800, 1500],  # meters
            "time": [30, 45, 60, 90, 120, 180, 240, 360, 480, 900, 1800]  # seconds
        }
    )
```
We will use these functions to simulate database queries. Don't feel obligated to follow this exact format.
```python
def get_player_elo(player: string, challenge: string) -> float:
    ...

def set_player_elo(player: string, challenge: string, elo: float):
    ...
```
First swim: 
* 200m in 180 seconds (3 minutes)
* Success (completed within target time)
```python
swimmer_elo = get_player_elo("hunter", "Swimming Challenge")

new_swimmer_elo, challenge_elo = swimming.compare_elo(
    player_elo=swimmer_elo,
    challenge_values=(200, 180),  # (distance, time)
    outcome=1.0  # Success
)

set_player_elo("hunter", "Swimming Challenge", new_swimmer_elo)
```
Let's find similarly difficult challenges to our previous challenge.
```python
similar_challenges = swimming.get_nearest_challenges(challenge_elo)
print("\nSimilar difficulty swims:")
for elo, values in similar_challenges[:3]:
    mins = values[1] // 60
    secs = values[1] % 60
    print(f"{values[0]}m in {mins}:{secs:02d} (ELO: {elo:.1f})")
```
Second swim: 
* 400m in 480 seconds (8 minutes)
* Failed to meet target time
```python
swimmer_elo = get_player_elo("hunter", "Swimming Challenge")

new_swimmer_elo, challenge_elo = swimming.compare_elo(
    player_elo=swimmer_elo,
    challenge_values=(400, 480),
    outcome=0.0  # Failed to meet target time
)

set_player_elo("hunter", "Swimming Challenge", new_swimmer_elo)
```
Let's introduce this helper function that converts a win probability into the corresponding Elo rating difference between two competitors. Given a probability between 0 and 1 (exclusive), it returns the Elo rating difference that would result in that probability of success. For example, a probability of 0.75 returns approximately +190 points, indicating that a player rated 190 points higher than a challenge would have a 75% chance of success. This function implements the inverse of the standard Elo probability formula.
```python
def probability_to_elo_difference(probability):
    if probability <= 0 or probability >= 1:
        raise ValueError("Probability must be between 0 and 1 (exclusive).")

    elo_difference = -400 * math.log10((1 / probability) - 1)
    return elo_difference
```

We can combine `probability_to_elo_difference` with `get_nearest_challenges` to find challenges that match desired success probabilities for a player.

```python
player_elo = get_player_elo("hunter", "Swimming Challenge")
# Find "easy" challenges (80% success chance). # ~1300 Elo (assuming hunter has 1500 elo)
easy_target = player_elo - probability_to_elo_difference(0.8)
easy_challenges = running_challenge.get_nearest_challenges(easy_target)
print("\nEasy challenges (80% success chance):")
for elo, values in easy_challenges[:3]:
    print(f"Distance: {values[0]}m, Elevation: {values[1]}m (ELO: {elo:.1f})")
```
For a 50% chance of completion we don't need to use this function (as the player's elo is the challenge ELO at which they have a 50% chance of completion).
```python
# Find "challenging" workouts (50% success chance)
medium_target = player_elo  # ~1500 (assuming hunter has 1500 elo)
challenging = running_challenge.get_nearest_challenges(medium_target)
print("\nChallenging workouts (50% success chance):")
for elo, values in challenging[:3]:
    print(f"Distance: {values[0]}m, Elevation: {values[1]}m (ELO: {elo:.1f})")
```
```python
# Find "stretch" goals (20% success chance)
hard_target = player_elo - probability_to_elo_difference(0.2)  # ~1700 Elo (assuming hunter has 1500 elo)
stretch_goals = running_challenge.get_nearest_challenges(hard_target)
print("\nStretch goals (20% success chance):")
for elo, values in stretch_goals[:3]:
    print(f"Distance: {values[0]}m, Elevation: {values[1]}m (ELO: {elo:.1f})")
```
This example demonstrates how the system provides appropriately scaled challenges for players of different skill levels while maintaining the same probability of success.
```python
# Two players with different skill levels
beginner_elo = get_player_elo("bob", "Swimming Challenge")  # 1200 Elo
advanced_elo = get_player_elo("Joe", "Swimming Challenge")  # 1800 Elo

# Find challenges with 50% success probability for each player
target_probability = 0.5

# Calculate target ratings for 50% success chance
beginner_target = beginner_elo - probability_to_elo_difference(target_probability)  # ~1200 Elo
advanced_target = advanced_elo - probability_to_elo_difference(target_probability)  # ~1800 Elo


# Get appropriate challenges for each player
beginner_challenges = running_challenge.get_nearest_challenges(beginner_target)
advanced_challenges = running_challenge.get_nearest_challenges(advanced_target)

print("Beginner Runner (ELO: 1200)")
print("Suggested challenges with 50% success chance:")
for elo, values in beginner_challenges[:3]:
    print(f"Distance: {values[0]}m, Elevation: {values[1]}m (ELO: {elo:.1f})")

print("\nAdvanced Runner (ELO: 1800)")
print("Suggested challenges with 50% success chance:")
for elo, values in advanced_challenges[:3]:
    print(f"Distance: {values[0]}m, Elevation: {values[1]}m (ELO: {elo:.1f})")
```

Save updated challenge system
```python
serialize_challenge_to_csv(swimming, "swimming_challenge.csv")
```