### Game Backlog — Requirements & User Stories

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

**GBR-001 — Status categories**  
As a user, I want each game to have exactly one status (Backlog, Currently Playing, or Played).  
I want to categorize games consistently.  
So that I can organize my library by progress.

**GBR-002 — Add game**  
As a user, I want to add a new game with a required title, defaulting to Backlog.  
I want a quick way to start tracking a game.  
So that I can manage what I intend to play.

**GBR-003 — Change status**  
As a user, I want to change a game’s status at any time.  
I want to reflect my current progress.  
So that my lists stay accurate.

**GBR-004 — Rate game**  
As a user, I want to optionally rate any game from 1 to 5 stars.  
I want to record my opinion.  
So that I can compare games by my ratings.

**GBR-005 — Edit game**  
As a user, I want to edit only a game’s status and rating.  
I want to update progress and evaluation without altering identity.  
So that core game details remain stable.

**GBR-006 — Delete game**  
As a user, I want to delete a game with a confirmation step.  
I want to avoid accidental removals.  
So that I don’t lose data by mistake.

**GBR-007 — Prevent duplicates**  
As a user, I want duplicate titles to be blocked (case-insensitive).  
I want a clean, non-redundant library.  
So that I don’t track the same game twice.

**GBR-008 — Favorites**  
As a user, I want to mark or unmark games as Favorite without changing status.  
I want to highlight top picks independently.  
So that I can quickly find my preferred games.

**GBR-009 — Favorites view**  
As a user, I want a view listing only Favorite games.  
I want direct access to favorites.  
So that I can browse my top picks faster.

**GBR-010 — Played view**  
As a user, I want a view of Played games with their ratings.  
I want to review finished games at a glance.  
So that I can reflect on what I’ve completed.

**GBR-011 — Currently Playing view**  
As a user, I want a view of Currently Playing games.  
I want to see what I’m actively playing.  
So that I can focus on current titles.

**GBR-012 — Backlog view**  
As a user, I want a view of Backlog games.  
I want to plan future play sessions.  
So that I can decide what to play next.

**GBR-013 — Profile: stats**  
As a user, I want my profile to show total counts per status.  
I want a snapshot of my progress.  
So that I can track overall completion trends.

**GBR-014 — Profile: status donut**  
As a user, I want a donut chart of status distribution.  
I want a visual breakdown of my library.  
So that I can understand my backlog balance.

**GBR-015 — Search**  
As a user, I want case-insensitive title search.  
I want to find games quickly.  
So that I can locate a game without exact casing.

**GBR-016 — Filter**  
As a user, I want to filter by status and by Favorite.  
I want to narrow results to relevant items.  
So that I can focus on specific subsets.

**GBR-017 — Sort**  
As a user, I want to sort by title, rating, or date added.  
I want flexible ordering.  
So that I can view the list in the most useful sequence.

**GBR-018 — Validation messages**  
As a user, I want clear errors for missing title, invalid rating, or duplicates.  
I want immediate guidance to fix input.  
So that I can correct issues without guessing.

**GBR-019 — Data storage**  
As a user, I want local persistence of my data.  
I want my library to survive browser sessions.  
So that I don’t lose my list when I close the app.

**GBR-020 — Ratings distribution**  
As a user, I want a bar chart of ratings (1–5).  
I want to analyze how I rate games overall.  
So that I can understand my rating patterns.
