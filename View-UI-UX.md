## Flow Map
![Group 50 (1)](https://github.com/user-attachments/assets/5169d855-5789-4aff-a496-470107282ed0)


## Title Screen + Onboarding
Github Links
* [Title Screen](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/LaunchView.swift#L10)
* [Signup Screen](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/RegisterView.swift#L13)
* [Login Screen](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/LoginView.swift#L17)
* [Login Button](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/LoginRegisterButton.swift#L12)

Title screen contains the title and tagline of the app. Also contains two buttons that lead to sign up and login respectively. Users can sign up and log in with their email and password. Upon registration, the app will redirect the user to fill out a fitness survey in order to give the user their initial ELO. 

<img width="866" alt="Screenshot 2024-11-11 at 1 49 48 PM" src="https://github.com/user-attachments/assets/86e1d921-05a1-42e6-9fc0-2e382f18f395">

## Dashboard
Github Links
* [Dashboard Screen](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/HomeView.swift#L13)
* [Game Card Component (used within dashboard)](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/GameCard.swift#L11)
We made workout verification accessible directly from the home screen to allow users to easily update their goal status. From usability testing, we found that only 29% of users were able to successfully mark a workout as completed, so we modified this screen to simplify how they can upload and verify each workout. We also modified the contents of the individual game cards to display their goal and progress for that week. This makes it easier for users to quickly see what exercises they have to complete across different games for that week.  This screen also shows the user’s completed tasks for the week to help them track their progress in each of their games.

![TitleOnboarding](https://github.com/samuelbv9/SteadyFit/blob/main/image/dashboard.png?raw=true)

## Add Game Screen
Github Links
* [Add a Game Screen](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/JoinGameView.swift#L10)

We moved join/create game buttons to a separate screen to simplify the main dashboard and ensure that users are easily able to participate in games. 71% of users were able to create a game successfully, and 86% could join a game successfully, so we clarified this flow by creating a separate plus button in the bottom navigation bar and making the join/create buttons larger on the screen.

![TitleOnboarding](https://github.com/samuelbv9/SteadyFit/blob/main/image/add_game.png?raw=true)

## Join a Game
Github Links
* [Join a Game Screen](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/JoinGameView.swift#L69)
* [User Input Components (e.g dropdown menu, text fields, etc)](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/ComponentsView.swift#L10)

We removed the view game details screen because it contained redundant information, since users would be redirected to the game details page anyways. Removing that screen streamlined the process to join a game by reducing the number of clicks needed. This screen simply prompts the user to enter the game code and password (if required) for their desired game. If game is joined successfully, the app redirects the user to their dashboard, where the game is added. 

<img width="240" alt="Screenshot 2024-11-11 at 1 52 02 PM" src="https://github.com/user-attachments/assets/7040455b-7833-4eb2-8db6-5b4b174f9434">

## Create a Game
Github Links
* [Create a Game Screens](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/CreateGameView.swift#L24)
* [User Input Components (e.g dropdown menu, text fields, etc)](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/ComponentsView.swift#L10)

We separated the create game flow into multiple pages so as to not overwhelm the user: workout details, bet details, and setting a password. By clicking through each page, they can gradually add more information to their game, resulting in a relatively simple process. We chose to include a password option to each game to ensure that users are able to secure their game from strangers joining. If the game is successfully created, the app will redirect the user to their dashboard, where they will be able to see their newly created game. 

<img width="810" alt="Screenshot 2024-11-11 at 1 52 45 PM" src="https://github.com/user-attachments/assets/dff05406-4fd2-4d0c-9978-3be6bf837354">

## View Game
Github Links
* [View Game Screens](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/ActiveGameView.swift#L19)
* [Apple Verification Loading Screen](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/LoadingView.swift#L10)
* [Game Completed Screen](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/GameCompletedView.swift#L12)

This screen shows the details for a particular user within a specific game, specifically their goals, bet details, and fellow participants. Since most users struggled to complete and verify their workouts, we increased the visibility of the button by changing the color and rephrased the text from “Add another workout” to “Upload & verify workout.” After clicking the verify button, the user is shown a specific verification screen to confirm that their workout was logged. Essentially, this screen helps users understand how their workout is being tracked by confirming that it was successfully uploaded. Next, the main goal status page updates to show a “Task Completed” bar instead of the upload button. After the completion of the game, this bar disappears, and the user can revisit the game to see their overall completion and the bet status at the end of the game.

![TitleOnboarding](https://github.com/samuelbv9/SteadyFit/blob/main/image/view_game.png?raw=true)

## Week Completed
Github Links
(This is an MVP feature, have not begun implementing yet)
Once a week is completed, users will be presented with a button that will show them their weekly payout. They will be able to see how much they have gained/lost. 

<img width="534" alt="Screenshot 2024-11-11 at 1 56 09 PM" src="https://github.com/user-attachments/assets/04b5ce06-88ae-4310-901c-a463444319a5">

