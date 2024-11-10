## Flow Map
![Flow Map](https://github.com/samuelbv9/SteadyFit/blob/main/image/flow_map.jpg?raw=true)

## Title Screen + Onboarding

Title screen contains the title and tagline of the app. Also contains two buttons that lead to sign up and login respectively. Users can sign up and log in with their email and password. Upon registration or sign in, the app will redirect the user to their dashboard. 

![TitleOnboarding](https://github.com/samuelbv9/SteadyFit/blob/main/image/onboarding.png?raw=true)

## Dashboard

We made workout verification accessible directly from the home screen to allow users to easily update their goal status. From usability testing, we found that only 29% of users were able to successfully mark a workout as completed, so we modified this screen to simplify how they can upload and verify each workout. We also modified the contents of the individual game cards to display their goal and progress for that week. This makes it easier for users to quickly see what exercises they have to complete across different games for that week.  This screen also shows the user’s completed tasks for the week to help them track their progress in each of their games.

![TitleOnboarding](https://github.com/samuelbv9/SteadyFit/blob/main/image/dashboard.png?raw=true)

## Add Game Screen

We moved join/create game buttons to a separate screen to simplify the main dashboard and ensure that users are easily able to participate in games. 71% of users were able to create a game successfully, and 86% could join a game successfully, so we clarified this flow by creating a separate plus button in the bottom navigation bar and making the join/create buttons larger on the screen.

![TitleOnboarding](https://github.com/samuelbv9/SteadyFit/blob/main/image/add_game.png?raw=true)

## Join a Game

We removed the view game details screen because it contained redundant information, since users would be redirected to the game details page anyways. Removing that screen streamlined the process to join a game by reducing the number of clicks needed. This screen simply prompts the user to enter the game code and password for their desired game.

![TitleOnboarding](https://github.com/samuelbv9/SteadyFit/blob/main/image/join_game.png?raw=true)

## Create a Game

We separated the create game flow into multiple pages so as to not overwhelm the user: workout details, bet details, and setting a password. By clicking through each page, they can gradually add more information to their game, resulting in a relatively simple process. We chose to include a password option to each game to ensure that users are able to secure their game from strangers joining. On the final screen, users are also shown the randomly assigned game code for their game, which they can then share with their friends to allow them to join.

![TitleOnboarding](https://github.com/samuelbv9/SteadyFit/blob/main/image/create_game.png?raw=true)

## View Game

This screen shows the details for a particular user within a specific game, specifically their goals, bet details, and fellow participants. Since most users struggled to complete and verify their workouts, we increased the visibility of the button by changing the color and rephrased the text from “Add another workout” to “Upload & verify workout.” After clicking the verify button, the user is shown a specific verification screen to confirm that their workout was logged. Essentially, this screen helps users understand how their workout is being tracked by confirming that it was successfully uploaded. Next, the main goal status page updates to show a “Task Completed” bar instead of the upload button. After the completion of the game, this bar disappears, and the user can revisit the game to see their overall completion and the bet status at the end of the game.

![TitleOnboarding](https://github.com/samuelbv9/SteadyFit/blob/main/image/view_game.png?raw=true)

