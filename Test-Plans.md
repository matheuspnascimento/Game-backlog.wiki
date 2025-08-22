# Software Testing Leadership — with Júlio de Lima
## Adapted Test Plan & Strategy
_Based on ISO-29119-3._

**Legend**
- 🟢 **green** = tests passed
- 🔴 **red** = tests failed
- 🟠 **orange** = uncertain; discuss with the PO
- ✅/**❌**/**❓** column mirrors the color status.

---

### Estimate: Medium / 2. User Stories & Test Effort Estimates

| Code | Description | Effort | Status | Mark |
|:--|:--|:--|:--:|:--:|
| GBR-01 | Add a new game to the backlog | low |  |  |
| GBR-02 | Change status | low |  |  |
| GBR-03 | Rate game | low |  |  |
| GBR-04 | Edit game | low |  |  |
| GBR-05 | Delete game | low |  |  |
| GBR-06 | Prevent duplicates | low |  |  |
| GBR-07 | Favorites | low |  |  |
| GBR-08 | Favorites view | low |  |  |
| GBR-09 | Played view | low |  |  |
| GBR-10 | Currently Playing view | low |  |  |
| GBR-11 | Backlog view | low |  |  |
| GBR-12 | Profile: stats | medium |  |  |
| GBR-13 | Profile: status donut | medium |  |  |
| GBR-14 | Search | medium |  |  |
| GBR-15 | Filter | medium |  |  |
| GBR-16 | Sort | medium |  |  |
| GBR-17 | Validation messages | low |  |  |
| GBR-18 | Data storage | low |  |  |
| GBR-19 | Profile: ratings distribution | medium |  |  |
| GBR-20 | Status categories | medium |  |  |

### Estimate: Medium / 3. Test Conditions & Layers (what to test)

| ID | Condition | Expected Result | Layer | Status | Mark |
|:--|:--|:--|:--|:--:|:--:|
| 1 | Add a new game to the backlog | The game should appear on the backlog section | Web | 🟠 | ❓ |
| 2 | Add a film title | Shouldn’t appear any result | Web | 🟠 | ❓ |
| 3 | Be vague about the game title | ? | Web | 🟠 | ❓ |

### GBR-01: Add game / GBR-02: Change status

| ID | Condition | Expected Result | Layer | Status | Mark |
|:--|:--|:--|:--|:--:|:--:|
| 1 | Move a game from backlog to playing | The game should disappear from the backlog and appear on playing section | Web | 🟢 | ✅ |

### GBR-02: Change status / GBR-03: Rate game

| ID | Condition | Expected Result | Layer | Status | Mark |
|:--|:--|:--|:--|:--:|:--:|
| 1 | Rate a game with 4 stars | The game should show 4 stars | Web | 🔴 | ❌ |

### GBR-03: Rate game / GBR-04: Edit game

| ID | Condition | Expected Result | Layer | Status | Mark |
|:--|:--|:--|:--|:--:|:--:|
| 1 | Change a rating from 4 to 1 star | The game should show 1 star instead of 4 | Web | 🟢 | ✅ |

### GBR-04: Edit game / GBR-05: Delete game

| ID | Condition | Expected Result | Layer | Status | Mark |
|:--|:--|:--|:--|:--:|:--:|
| 1 | Delete a game from any section | A confirmation modal should appear; after confirming, the game should disappear | Web | 🟢 | ✅ |

### GBR-05: Delete game / GBR-06: Prevent duplicates

| ID | Condition | Expected Result | Layer | Status | Mark |
|:--|:--|:--|:--|:--:|:--:|
| 1 | Add a repeated game to the backlog | A repeated game shouldn’t be added | Web | 🟢 | ✅ |

### GBR-06: Prevent duplicates / GBR-07: Favorites

| ID | Condition | Expected Result | Layer | Status | Mark |
|:--|:--|:--|:--|:--:|:--:|
| 1 | Add a played game to favorites | It should appear in favorites and stay on played | Web | 🟢 | ✅ |
| 2 | Add a backlog game to favorites | It should appear in
