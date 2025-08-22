# Game Backlog — Requirements & User Stories

## Functional Requirements

| ID      | Requirement Title              | Description                                                                 |
|---------|--------------------------------|-----------------------------------------------------------------------------|
| GBR-001 | Status categories              | A game has exactly one status: **Backlog**, **Currently Playing**, or **Played**. |
| GBR-002 | Add game                       | The user can add a game with **Title** (required). Default status: **Backlog**.   |
| GBR-003 | Change status                  | The user can change a game’s status at any time.                           |
| GBR-004 | Rate game                      | The user can optionally rate any game **1–5 stars**.                       |
| GBR-005 | Edit game                      | The user can edit **Status** and **Rating** only.                          |
| GBR-006 | Delete game                    | The user can remove a game from the library. **Confirm before delete.**    |
| GBR-007 | Prevent duplicates             | Do not allow duplicate **Title** (case-insensitive).                       |
| GBR-008 | Favorites                      | The user can mark/unmark any game as **Favorite**. Does not change status. |
| GBR-009 | Favorites view                 | Provide a view that lists only **Favorite** games.                          |
| GBR-010 | Played view                    | Show **Played** games with their star ratings.                             |
| GBR-011 | Currently Playing view         | Show games marked as **Currently Playing**.                                |
| GBR-012 | Backlog view                   | Show games marked as **Backlog**.                                          |
| GBR-013 | Profile: stats                 | Profile shows total counts per status.                                     |
| GBR-014 | Profile: status donut          | Show a donut chart of status distribution.                                 |
| GBR-015 | Search                         | Search games by **Title** (case-insensitive).                              |
| GBR-016 | Filter                         | Filter by **Status** and by **Favorite**.                                  |
| GBR-017 | Sort                           | Sort by **Title**, **Rating**, and **Date Added**.                         |
| GBR-018 | Validation messages            | Show clear errors for missing **Title**, invalid **Rating**, or duplicates.|
| GBR-019 | Data storage                   | Use local storage for persistence.                                         |
| GBR-020 | Profile: ratings distribution  | Show ratings (1–5 stars) as a bar chart.                                   |

## User Stories

**GBR-001**
As a user
I want to assign exactly one status to each game (Backlog, Currently Playing, or Played)
So that I can clearly organize my game library by progress state

**GBR-002**
As a user
I want to add a new game with a required title and default it to Backlog
So that I can start tracking games I want to play

**GBR-003**
As a user
I want to change a game's status at any time
So that I can reflect my current progress accurately

**GBR-004**
As a user
I want to optionally rate any game from 1 to 5 stars
So that I can record my opinion about the game

**GBR-005**
As a user
I want to edit only the status and rating of a game
So that I can update its progress and my evaluation without changing its identity

**GBR-006**
As a user
I want to delete a game from the library with confirmation
So that I can clean up my list and avoid accidental deletions

**GBR-007**
As a user
I want to prevent adding games with duplicate titles (case-insensitive)
So that I can keep my game list clean and avoid confusion

**GBR-008**
As a user
I want to mark or unmark any game as Favorite without changing its status
So that I can highlight my favorite games independently of their progress

**GBR-009**
As a user
I want to view only the games marked as Favorite
So that I can easily find my most liked or important games

**GBR-010**
As a user
I want to view all games marked as Played along with their ratings
So that I can review my completed games and their evaluations

**GBR-011**
As a user
I want to view all games marked as Currently Playing
So that I can see what I’m actively playing

**GBR-012**
As a user
I want to view all games marked as Backlog
So that I can plan which games to play next

**GBR-013**
As a user
I want to see the total number of games per status in my profile
So that I can track the overall progress of my game library

**GBR-014**
As a user
I want to view a donut chart showing the distribution of game statuses
So that I can visualize how my games are divided between Backlog, Playing, and Played

**GBR-015**
As a user
I want to search games by title in a case-insensitive way
So that I can find games more easily

**GBR-016**
As a user
I want to filter games by status and by Favorite
So that I can narrow down my view to relevant games

**GBR-017**
As a user
I want to sort games by title, rating, or date added
So that I can organize the list in the way I prefer

**GBR-018**
As a user
I want to receive clear error messages for invalid inputs or duplicates
So that I can correct mistakes quickly and ensure valid entries

**GBR-019**
As a user
I want to store data locally
So that my game list persists across sessions

**GBR-020**
As a user
I want to view a bar chart showing rating distribution from 1 to 5 stars
So that I can analyze how I rate my games overall
