# Test Charter — Contrary Approach

*Modeling, Documentation, and Test Execution — with Júlio de Lima*

> **Session Report**  
> Inspired by John Bach’s Session-Based Test Management (2001).

## Session Data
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
- (I) Repeatedly entering “**Assassin’s Creed**” returned multiple identical results for a cover containing three games — “**Valhalla, Odyssey, and Origins**” (likely a bundle).
- (I) Adding “**Kill Bill**” returned an item without a cover image. There may be an underground game by that name. Entering names of TV series returned nothing.
- Adding movie titles that also have games with the same name caused the system to return a game that contains that name.
- Entering random strings with special characters like “**!@#$%**” or numbers like “**542524**” sometimes returned an empty cover with that title.

\* Entries can be (I)nformation or (R)isk.

## Defects
- No explicit defects found; only observations.

## Questions
- What should the system return when the title is not a game? Or when there is no cover art?
- How should the system handle movie titles?
- How should the system handle random titles with special characters?

---

Template extrated from the course *Modeling, Documentation, and Test Execution* with Júlio de Lima. Learn more at https://www.juliodelima.com.br/.
