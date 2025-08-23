# Test Case

| Standard | ISO-29119-3 |
|---|---|
| Course | Modeling, Documentation, and Test Execution — with Júlio de Lima |

## ID 1 — Add a new game to the backlog

| Field | Value |
|---|---|
| **ID** | 1 |
| **Title** | Add a new game to the backlog |
| **Priority** | High |
| **Traceability** | GBR-01 |
| **Pre-Conditions** | Have the system running locally with the IGDB API keys. |

### Steps

| Step | Action | Expected Results |
|---|---|---|
| 1 | Click **Add Game** | The modal to enter the game information should appear. |
| 2 | Type the game name | N/A |
| 3 | Choose which category I want | The button should reflect my choice. |
| 4 | Give a rating (optional) | The stars should reflect my choice. |
| 5 | Click **Confirm** | The added game should appear in the backlog. |

### Post-Conditions

| Post-Conditions |
|---|
| The added game should appear in the backlog with the cover art matching the entered title. |

---

## ID 2 — Change game status

| Field | Value |
|---|---|
| **ID** | 2 |
| **Title** | Change game status |
| **Priority** | High |
| **Traceability** | GBR-02 |
| **Pre-Conditions** | Have a game added in any category on the site. |

### Steps

| Step | Action | Expected Results |
|---|---|---|
| 1 | Click to edit a game | The modal to edit the game information should appear. |
| 2 | Select a different category | N/A |
| 3 | Click **Save** | The game should appear in the new category. |

### Post-Conditions

| Post-Conditions |
|---|
| — |

---

## ID 3 — Rate game

| Field | Value |
|---|---|
| **ID** | 3 |
| **Title** | Rate game |
| **Priority** | High |
| **Traceability** | GBR-03 |
| **Pre-Conditions** | Have a game added in any category on the site. |

### Steps

| Step | Action | Expected Results |
|---|---|---|
| 1 | Click to edit a game | The modal to edit the game information should appear. |
| 2 | Click **4** stars for the game | **4** yellow stars should appear. |
| 3 | Click **Save** | The game should appear with the new rating. |

### Post-Conditions

| Post-Conditions |
|---|
| — |
