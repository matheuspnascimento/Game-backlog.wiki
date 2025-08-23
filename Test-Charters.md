## Contrary Approach

> Modeling, Documentation, and Test Execution

> **Session Report**  
> Inspired by John Bach’s Session-Based Test Management (2001).

| Start Date & Time     | Tester               | Module   |
|-----------------------|----------------------|----------|
| August 22, 2025 13:55 | Matheus Nascimento   | Add game |

## Test Charter
- **Explore** adding games.
- **Heuristic:** Testing Wisdom, focusing on **adopting the contrary approach**.
- **Purpose:** Determine whether the software handles situations where the user attempts actions contrary to business rules.

## Session Length
5 minutes 20s.

## Notes*
- (I) Typing the number **4** returned the expansion “**The Sims 4 business & hobbies**”.
- (R) Repeatedly entering “**Assassin’s Creed**” returned multiple identical results for a cover containing three games — “**Valhalla, Odyssey, and Origins**” (likely a bundle).
- (R) Adding “**Kill Bill**” returned an item without a cover image. There may be an underground game by that name. Entering names of TV series returned nothing.
- (I) Adding movie titles that also have games with the same name caused the system to return a game that contains that name.
- (R) Entering random strings with special characters like “**!@#$%**” or numbers like “**542524**” sometimes returned an empty cover with that title.

\* Entries can be (I)nformation or (R)isk.

## Defects
- No explicit defects found; only observations.

## Questions
- What should the system return when the title is not a game? Or when there is no cover art?
- How should the system handle movie titles?
- How should the system handle random titles with special characters?

---

Template extrated from the course *Modeling, Documentation, and Test Execution* with Júlio de Lima. Learn more at https://www.juliodelima.com.br/.

## Second Test Charter - CRUD

*Modeling, Documentation, and Test Execution — with Júlio de Lima*

> **Session Report**  
> Inspired by John Bach’s Session-Based Test Management (2001).

| Start Date & Time       | Tester               | Module   |
|-------------------------|----------------------|----------|
| August 22, 2025 14:05   | Matheus Nascimento   | Add game |

## Test Charter
- **Explore** adding games.
- **Heuristic:** CRUD.
- **Purpose:** Discover whether data are being persisted and listed correctly.

## Session Length
10 minutes.

## Notes*
- (I) When trying to add a new game, the button doesn’t always work. Sometimes I have to wait a few seconds or make more than one attempt for it to add. Investigate why. Maybe there’s a time limit to send a new request to the API.
- (I) It’s only possible to delete one game at a time. If I want to delete several games, I’ll have a lot of manual work.
- (R) It’s not possible to add a game that already exists in the catalog, but clicking **Add Game** and **Save** several times quickly before the game is added inserts multiple instances of that game.
- (R) If I try to add “Fallout New Vegas” twice, the system returns “Duplicate title.” But if I type “New Vegas” it returns another instance of Fallout New Vegas and does not consider it a duplicate. The same happens with “Vegas New.” That is, I can add the same game as many times as I want as long as I vary the title name.

\* Entries can be (I)nformation or (R)isk.

## Defects
- It’s possible to add multiple instances of the same game by quickly clicking **Save** when adding a game for the first time.
- I can return the same instance of the same game by typing variations of the title.

## Questions
- Should there be a way to delete multiple games in sequence?
- How should the system handle duplicates?

---

Extracted from the course *Modeling, Documentation, and Test Execution* with Júlio de Lima. Learn more at https://www.juliodelima.com.br/.

