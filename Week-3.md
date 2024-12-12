# Sports App Use Case Diagram
This page provides an in-depth explanation of the Sports App use case diagram. The diagram showcases the primary actors, their interactions, and the features supported by the application.

![UseCases (1)](https://github.com/user-attachments/assets/20fc245c-5396-41ca-b317-f0cf7d77fddd)

## Actors
The following actors are involved in the system:
1. **User**
- Represents the primary users of the platform, such as sports fans, fantasy players, and analysts.
- Responsible for interacting with the app features, including managing accounts, searching for players/teams, and accessing real-time stats.
2. **Admin**
- Represents the administrator responsible for managing and maintaining the application backend, ensuring the site operates smoothly.
3. **Third-Party Data Source**
- External providers that supply real-time data such as player statistics, team rosters, game schedules, and results.

## Use Cases
1. **Login**
- Description:
  Allows the user to securely log into their account
- Actor: User

2. **Create Account**
- Description:
  Enables new users to sign up and create a profile on the platform.
- Actor: User

3. **Manage Profile**
- Description:
Lets users edit and update their account details, including preferences for favorite teams or players.
- Actor: User

4. **Search for Players/Teams**
- Description:
Users can search for specific players or teams to view their details, stats, and performance history.
- Actor: User

5. **Follow Teams/Players**
- Description:
Users can follow their favorite teams or players to receive updates and notifications.
- Actor: User
- Includes: View Real-Time Stats

6. **Post in Community Feed**
- Description:
Allows users to engage with the community by sharing thoughts or discussing games, teams, and players.
- Actor: User

7. **View Real-Time Stats**
- Description:
Provides users with up-to-date statistics for teams and players.
- Actor: User
- Includes:
  - Fetch Real-Time Data
  - Follow Teams/Players
- Extends:
  - Search for Players/Teams
  - Receive Notifications

8. **Receive Notifications**
- Description:
Sends notifications to users about important updates, such as live scores, trades, and upcoming games.
- Actor: User
- Extends: View Real-Time Stats

9. **Fetch Real-Time Data**
- Description:
Retrieves live data from third-party data sources, ensuring the app provides accurate and timely information.
- Actor: Third-Party Data Source
- Includes: View Real-Time Stats

10. **Administer Site**
- Description:
Allows the administrator to manage the platform, such as updating content, fixing issues, or overseeing user activity.
- Actor: Admin