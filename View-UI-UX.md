## Flow Map
![Group 57 (2)](https://github.com/user-attachments/assets/58623fe4-f2a7-460b-8be6-54f491e5013e)



## Title Screen + Onboarding
Github Links
* [Title Screen](https://github.com/samuelbv9/SteadyFit/blob/12f4608130e33dfae57746807ab1b91e14635998/SteadyFit/Views/LaunchView.swift#L10C1-L48C2)
* [Signup Screen](https://github.com/samuelbv9/SteadyFit/blob/12f4608130e33dfae57746807ab1b91e14635998/SteadyFit/Views/RegisterView.swift#L13C1-L92C2)
* [Login Screen](https://github.com/samuelbv9/SteadyFit/blob/12f4608130e33dfae57746807ab1b91e14635998/SteadyFit/Views/LoginView.swift#L17C1-L95C2)
* [Login/Register Button](https://github.com/samuelbv9/SteadyFit/blob/12f4608130e33dfae57746807ab1b91e14635998/SteadyFit/Views/LoginRegisterButton.swift#L12C1-L31C2)
* [Onboarding (Apple Health)](https://github.com/samuelbv9/SteadyFit/blob/12f4608130e33dfae57746807ab1b91e14635998/SteadyFit/Views/OnboardingView.swift#L35C1-L196C2)
* [Onboarding (Survey)](https://github.com/samuelbv9/SteadyFit/blob/12f4608130e33dfae57746807ab1b91e14635998/SteadyFit/Views/OnboardingView.swift#L285C1-L367C2)
* [Onboarding (Display ELO)](https://github.com/samuelbv9/SteadyFit/blob/12f4608130e33dfae57746807ab1b91e14635998/SteadyFit/Views/OnboardingView.swift#L368C1-L416C2)

Title screen contains the title and tagline of the app. Also contains two buttons that lead to sign up and login respectively. Users can sign up and log in with their email and password. Upon registration, the app will redirect the user to the onboarding process. The app will attempt to fetch the user's apple health information– if not, users will need to manually fill out a survey. Once the Apple Health information (or survey) is filled out, the app will display the ELO score and redirect the user to the dashboard. 

<img width="565" alt="Screenshot 2024-12-09 at 9 46 45 AM" src="https://github.com/user-attachments/assets/1cb3e791-fef9-4bf2-afd2-02f6fe30416e">

## Dashboard
Github Links
* [Dashboard Screen](https://github.com/samuelbv9/SteadyFit/blob/4f1b09255af4296a9be637e80238b7b2e7780efa/SteadyFit/Views/HomeView.swift#L13C1-L57C2)
* [Game Card Component (used within dashboard)](https://github.com/samuelbv9/SteadyFit/blob/12f4608130e33dfae57746807ab1b91e14635998/SteadyFit/Views/GameCard.swift#L14C1-L206C2)

We made workout verification accessible directly from the home screen to allow users to easily update their goal status. From usability testing, we found that only 29% of users were able to successfully mark a workout as completed, so we modified this screen to simplify how they can upload and verify each workout. We also modified the contents of the individual game cards to display their goal and progress for that week. This makes it easier for users to quickly see what exercises they have to complete across different games for that week.  This screen also shows the user’s completed tasks for the week to help them track their progress in each of their games.

![TitleOnboarding](https://github.com/samuelbv9/SteadyFit/blob/main/image/dashboard.png?raw=true)

## Add Game Screen
Github Links
* [Add a Game Screen](https://github.com/samuelbv9/SteadyFit/blob/12f4608130e33dfae57746807ab1b91e14635998/SteadyFit/Views/JoinGameView.swift#L10C1-L66C2)

We moved join/create game buttons to a separate screen to simplify the main dashboard and ensure that users are easily able to participate in games. 71% of users were able to create a game successfully, and 86% could join a game successfully, so we clarified this flow by creating a separate plus button in the bottom navigation bar and making the join/create buttons larger on the screen.

![TitleOnboarding](https://github.com/samuelbv9/SteadyFit/blob/main/image/add_game.png?raw=true)

## Join a Game
Github Links
* [Join a Game Screen](https://github.com/samuelbv9/SteadyFit/blob/12f4608130e33dfae57746807ab1b91e14635998/SteadyFit/Views/JoinGameView.swift#L69C1-L141C2)
* [User Input Components (e.g dropdown menu, text fields, etc)](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/ComponentsView.swift#L10)

We removed the view game details screen because it contained redundant information. Removing that screen streamlined the process to join a game by reducing the number of clicks needed. This screen simply prompts the user to enter the game code and password (if required) for their desired game. Users are also able to enter in the location based on the type of game they are joining. If game is joined successfully, the app redirects the user to their dashboard, where the game is added. 

![Join a Game](https://github.com/user-attachments/assets/a82f1ae3-6ac2-4d16-888d-1f1d7f18f7f8)

## Create a Game
Github Links
* [Create a Game Screens](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/CreateGameView.swift#L24)
* [User Input Components (e.g dropdown menu, text fields, etc)](https://github.com/samuelbv9/SteadyFit/blob/6bc2b67698edc528dd52283d9f0843690950c816/SteadyFit/Views/ComponentsView.swift#L10)

We separated the create game flow into multiple pages so as to not overwhelm the user. By clicking through each page, they can gradually add more information to their game, resulting in a relatively simple process. We chose to include a password option to each game to ensure that users are able to secure their game from strangers joining. If the exercise chosen for the game is swimming or strength training, users will be prompted to enter in an address that will be used when verifying their workouts. To clarify, this will not be the location set for everyone in the game–only for the creator of the game. If the game is successfully created, the app will redirect the user to their dashboard, where they will be able to see their newly created game. 

![Group 43](https://github.com/user-attachments/assets/be16adc0-0766-475c-9759-2265d9a05b1d)


## View Game
Github Links
* [View Game Screens](https://github.com/samuelbv9/SteadyFit/blob/12f4608130e33dfae57746807ab1b91e14635998/SteadyFit/Views/ActiveGameView.swift#L20C1-L440C2)
* [Apple Verification Loading Screen](https://github.com/samuelbv9/SteadyFit/blob/12f4608130e33dfae57746807ab1b91e14635998/SteadyFit/Views/LoadingView.swift#L10C1-L44C2)
* [Game Completed Screen](https://github.com/samuelbv9/SteadyFit/blob/12f4608130e33dfae57746807ab1b91e14635998/SteadyFit/Views/GameCompletedView.swift#L14C1-L242C4)

This screen shows the details for a particular user within a specific game, specifically their goals, bet details, and fellow participants. Since most users struggled to complete and verify their workouts, we increased the visibility of the button by changing the color and rephrased the text from “Add another workout” to “Upload & verify workout.” After clicking the verify button, the user is shown a specific verification screen to confirm that their workout was logged. Essentially, this screen helps users understand how their workout is being tracked by confirming that it was successfully uploaded. Next, the main goal status page updates to show a “Task Completed” bar instead of the upload button. Once a week is completed, the summary statistics in the selected game details screen will automatically update. We wanted to reduce the number of clicks a user had to do, so we decided to do an inline update rather than redirecting the user to another screen. After the completion of the game, this bar disappears, and the user can revisit the game to see their overall completion and the bet status at the end of the game.

![Group 52 (2)](https://github.com/user-attachments/assets/bf8ff8a4-dc68-40a6-bddb-f033b0c1ae42)

