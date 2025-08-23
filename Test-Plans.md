## Adapted Test Plan & Strategy  
_Based on ISO-29119-3._

**Legend**  
- 🟢 **green** = tests passed  
- 🔴 **red** = tests failed  
- 🟠 **orange** = flaky tests; discuss with the PM

---

## 1. Epic & Overall Test Effort Estimate

**Epic:** Game Backlog  
**Estimate:** Medium

---

## 2. User Stories & Test Effort Estimates

| Code   | Description                          | Effort  |
|:------:|--------------------------------------|:-------:|
| GBR-01 | Add a new game to the backlog        | Low     |  
| GBR-02 | Change status                        | Low     |
| GBR-03 | Rate game                            | Low     |
| GBR-04 | Edit game                            | Low     |
| GBR-05 | Delete game                          | Low     |
| GBR-06 | Prevent duplicates                   | Low     |
| GBR-07 | Favorites                            | Low     |
| GBR-08 | Favorites view                       | Low     |
| GBR-09 | Played view                          | Low     |
| GBR-10 | Currently Playing view               | Low     |
| GBR-11 | Backlog view                         | Low     |
| GBR-12 | Profile: stats                       | Medium  |
| GBR-13 | Profile: status donut                | Medium  |
| GBR-14 | Search                               | Medium  |
| GBR-15 | Filter                               | Medium  |
| GBR-16 | Sort                                 | Medium  |
| GBR-17 | Validation messages                  | Low     |
| GBR-18 | Data storage                         | Low     |
| GBR-19 | Profile: ratings distribution        | Medium  |
| GBR-20 | Status categories                    | Medium  |

---

## 3. Test Conditions (what to test)

### GBR-01 — Add game
| ID | Condition                       | Expected Result                                | Layer | Status |
|:--:|---------------------------------|------------------------------------------------|:-----:|:-----:|
| 1  | Add a new game to the backlog   | Game appears in the Backlog section            | Web   | 🟢🟠 |
| 2  | Add a film title                | No results should appear                       | Web   | 🟢🟠 |
| 3  | Be vague about the game title   | —                                              | Web   | 🟢🟠 |

### GBR-02 — Change status
| ID | Condition                              | Expected Result                                                                      | Layer | Status |
|:--:|----------------------------------------|--------------------------------------------------------------------------------------|:-----:|:-----:|
| 1  | Move a game from Backlog to Playing    | Game disappears from Backlog and appears in Playing                                  | Web   | 🟢 |

### GBR-03 — Rate game
| ID | Condition                 | Expected Result                | Layer | Status |
|:--:|---------------------------|--------------------------------|:-----:|:-----:|
| 1  | Rate a game with 4 stars  | Game shows 4 stars             | Web   | 🟢 |

### GBR-04 — Edit game
| ID | Condition                             | Expected Result                        | Layer | Status |
|:--:|---------------------------------------|----------------------------------------|:-----:|:-----:|
| 1  | Change rating from 4 to 1 star        | Game shows 1 star instead of 4         | Web   | 🟢 |

### GBR-05 — Delete game
| ID | Condition                      | Expected Result                                                        | Layer | Status |
|:--:|--------------------------------|------------------------------------------------------------------------|:-----:|:-----:|
| 1  | Delete a game from any section | Confirmation modal appears; after confirming, the game disappears      | Web   | 🟢 |

### GBR-06 — Prevent duplicates
| ID | Condition                          | Expected Result                     | Layer | Status |
|:--:|------------------------------------|-------------------------------------|:-----:|:-----:|
| 1  | Add a repeated game to the backlog | Repeated game cannot be added       | Web   | 🟢 |

### GBR-07 — Favorites
| ID | Condition                             | Expected Result                                                                  | Layer | Status |
|:--:|---------------------------------------|----------------------------------------------------------------------------------|:-----:|:-----:|
| 1  | Add a Played game to Favorites        | It appears in Favorites and remains in Played                                    | Web   | 🔴 |
| 2  | Add a Backlog game to Favorites       | It appears in Favorites and disappears from Backlog                              | Web   | 🟢 |

### GBR-08 — Favorites / Played / Playing / Backlog views
| ID | Condition                                                                 | Expected Result                                  | Layer | Status |
|:--:|---------------------------------------------------------------------------|--------------------------------------------------|:-----:|:-----:|
| 1  | Verify if games in each section were actually selected for that section   | Backlog/Playing/Played/Favorites show correct status | Web | 🟢 |

### GBR-09 — Charts / Donut Ratings
| ID | Condition                                                      | Expected Result                     | Layer | Status |
|:--:|----------------------------------------------------------------|-------------------------------------|:-----:|:-----:|
| 1  | Check if charts show the correct number per section            | Numbers match the actual counts     | Web   | 🟢 |

### GBR-10 — Search
| ID | Condition                                | Expected Result                                             | Layer | Status |
|:--:|------------------------------------------|-------------------------------------------------------------|:-----:|:-----:|
| 1  | Search for a game in any section         | The game appears                                            | Web   | 🟢 |
| 2  | Search for a game that doesn’t exist     | Nothing appears                                             | Web   | 🟢 |
| 3  | Search by partial name                   | “The Last of Us” appears when searching only for “Last”     | Web   | 🟢 |

### GBR-11 — Filter / Sort
| ID | Condition                   | Expected Result                                        | Layer | Status |
|:--:|-----------------------------|--------------------------------------------------------|:-----:|:-----:|
| 1  | Sort by last added          | Most recently added games appear first                 | Web   | 🟢 |
| 2  | Sort by rating              | Highest-rated games appear first                       | Web   | 🟢 |
| 3  | Sort by name                | Games appear A–Z                                       | Web   | 🟢 |

### GBR-12 — Message validation
| ID | Condition                                               | Expected Result                                   | Layer | Status |
|:--:|---------------------------------------------------------|---------------------------------------------------|:-----:|:-----:|
| 1  | Search for a game that doesn’t exist                    | Should return a message that the game is not listed | Web | 🟠 |
| 2  | Delete a game from any section                          | A confirmation box should appear and the game should disappear after that | Web | 🟢 |
| 3  | Add a game that is already added to any section         | Should appear a message saying the game is already added | Web | 🔴 |

### GBR-13 — Data Storage
| ID | Condition                                                       | Expected Result          | Layer | Status |
|:--:|-----------------------------------------------------------------|--------------------------|:-----:|:-----:|
| 1  | Add games and restart the application to see if data persists   | The data should persist | Web   | 🟢 |
| 2  | Reset the cookies and see if the data is lost                   | All the data is lost    | Web   | 🟢 |
---

## 4. Exploratory Testing Missions

- **Explore adding games**  
  With the Testing Wisdom Heuristic focusing on **Adopting the Opposite Approach**  
  To discover whether the software handles situations where the user attempts actions contrary to the business rule

- **Explore adding games**  
  With the **CRUD** heuristic  
  To discover whether the data is being persisted and listed correctly


---

## 5. Non-Functional Tests

### Usability
| Type           | Test                                           | Expected Result                          | Result | Status |
|:--------------:|------------------------------------------------|------------------------------------------|:------|:-----:|
| Responsiveness | Verify UI adapts to different screen sizes     | Should adapt well for desktop            | Adapted well for desktop, tablet, and laptop, but broke at all mobile resolutions. | 🟢🟠 |

---

## 6. Test Automation

| ID | Condition                                | Expected Result                                                        | Layer | Status |
|:--:|------------------------------------------|------------------------------------------------------------------------|:-----:|:-----:|
| 1  | Add a new game to the backlog            | Game appears in the Backlog section                                    | Web   | 🟢 |
| 2  | Move a game from Backlog to Playing      | Game disappears from Backlog and appears in Playing                     | Web   | 🟢 |
| 3  | Rate a game with 4 stars                 | Game shows 4 stars                                                     | Web   | 🟢 |
| 4  | Delete a game from any section           | Confirmation modal appears; after confirming, the game disappears      | Web   | 🟢 |
| 5  | Search for a game in any section         | The game appears                                                       | Web   | 🟢 |

---

## 7. Test Data Mapping

| Data                                                          | Type         | Owner              | Status |
|---------------------------------------------------------------|--------------|--------------------|:-----:|
| Environment variable with IGDB API keys to fetch game data    | Configuration| Matheus Nascimento | 🟢 |

---

## 8. Known Defects

| ID | Defect                                              | Layer | Status |
|:--:|-----------------------------------------------------|:-----:|:-----:|
| 1  | Cover art does not match the searched game name     | Web   | 🟢 |
| 2  | Layout breaks in buttons or information blocks      | Web   | 🟢 |
| 3  | Duplicate games                                     | Web   | 🟢 |

---

_Material extracted from the course **Software Testing Leadership** with Júlio de Lima. Learn more at www.juliodelima.com.br._
"""
with open('/mnt/data/test-plan-wiki.md', 'w', encoding='utf-8') as f:
    f.write(md)
print('/mnt/data/test-plan-wiki.md')
