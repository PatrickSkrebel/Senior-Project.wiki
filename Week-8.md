# **Heuristic Evaluation: Statz-Wizard**
Date: 11/28/2024
Evaluator: Patrick Skrebel

This evaluation assesses the usability of the Statz-Wizard website based on Nielsen’s 10 Usability Heuristics.

***

## 1. Keeping Users Informed
**Strengths**
- The interface provides clear feedback for actions:
 - Users can view live updates for player and team statistics on the respective pages.
 - Real-time game scores update dynamically, ensuring users see the latest data.
 - Profile pages show updates to favorite teams and players instantly when modified.

**Improvement Area**
- Include visual feedback (e.g., loading spinners) when real-time stats or news articles are fetching data.
- Add a status indicator for backend processes like saving favorites or updating profiles.

## 2. Familiar Language and Metaphors
**Strengths**
- Language used throughout the site aligns with user expectations:
  - Terms like "Team Stats," "Player Stats," and "Follow" resonate with sports fans.
  - News sections use straightforward headlines and timestamps, enhancing familiarity.
-Real-time stats mimic the presentation of official sports apps, making them intuitive for users.

**Improvement Area**
- Use recognizable metaphors, such as team logos, player images, or icons for sports like basketballs, footballs, and baseballs, to enhance connection with the real world.

## 3. Giving Users Control
**Strengths**
-  Users can:
  - Easily unfollow teams or players from their profiles.
  - Navigate back to the home screen or switch between sports seamlessly.
  - Exit stats pages and return to the homepage without losing progress.

**Improvement Area**
- Add a confirmation prompt for actions like unfollowing a team/player or clearing favorites to prevent accidental changes.
- Allow users to undo recent actions (e.g., accidentally unfollowing a player).

## 4. Maintaining a Consistent Experience
**Strengths**
- The design ensures consistency:
  - Navigation menus are uniform across NBA, NFL, and MLB sections.
  - Buttons such as "Follow" and "Unfollow" share a consistent style and behavior.
- Dropdown menus for filtering stats (e.g., "Season Type" or "Stat Category") follow common standards.

**Improvement Area**
- Ensure error messages (e.g., for failed API calls) are consistent in tone and design across all pages.

## 5. Preventing Mistakes
**Strengths**
- The system prevents users from accessing stats without selecting a specific team or player.
- Filters ensure users only see data relevant to their chosen sport (e.g., NBA filters don’t appear on NFL pages).

**Improvement Area**
- Add field validation to prevent empty searches or invalid inputs (e.g., searching for a nonexistent player).
- Disable unavailable options (e.g., teams or players with no stats for a season).

## 6. Reducing Mental Effort
**Strengths**
- Users see their favorite teams and players listed directly on their profile, eliminating the need to remember.
- Team pages display all available players, making navigation simple.
- Drop-down filters for seasons, stats, and leagues reduce cognitive load.

**Improvement Area**
-Add tooltips or brief descriptions for new users, explaining features like following teams or viewing advanced statistics.

## 7. Empowering Users with Options
**Strengths**
- Advanced users benefit from shortcuts, such as:
  - Quick access to favorite players/teams from the profile page.
  - Real-time game stats that update without refreshing the page.
- Stats filters (e.g., “Per Game” or “Totals”) provide flexibility for advanced sports analysts.

**Improvement Area**
- Add a quick-start tutorial for new users to familiarize them with key features.
- Allow customization of the homepage, such as showing favorite teams’ stats by default.

## 8. Keeping it Clean and Simple
**Strengths**
- The interface is clean and focused, with minimal distractions:
  - Stat tables and team/player pages prioritize relevant data.
  - Simple navigation menus keep the design uncluttered.

**Improvement Area**
- Simplify sections with dense information, such as filters, by hiding advanced options under expandable menus.
- Add whitespace or dividers to improve readability on stats-heavy pages.

## 9. Supporting Error Recovery
**Strengths**
- Error messages (e.g., “Failed to load stats”) clearly indicate issues when fetching data.
- Game data persistence ensures users can reaccess the correct stats after refreshing the page.

**Improvement Area**
- Provide actionable guidance in error messages, such as “Check your internet connection” or “Try reloading the page.”
- Highlight invalid inputs (e.g., incorrect search terms) dynamically.

## 10. Providing Help and Guidance
**Strengths**
- The intuitive layout minimizes the need for documentation.
- Team and player stats pages include clear labels, reducing confusion.

**Improvement Area**
- Add an FAQ page covering:
  - How to follow teams and players.
  - How real-time updates work.
  - How to resolve common errors.
- Include a quick tutorial or walkthrough for first-time users.