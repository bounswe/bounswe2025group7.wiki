# Customer Milestone 3 Report of CMPE 451 – Fall 2025

**Report Date:** 21.12.2025, 17:00  
**Group Number:** Group 7  

---

## 1. Weekly Reports and Meeting Notes

- **Weekly Reports:**  
  [Link to GitHub Wiki – Weekly Reports]

- **Meeting Notes:**  
  [Link to GitHub Wiki – Weekly Meeting Notes]

---

## 2. Project Documentation

- **Final SRS:**  
  [Link to updated SRS v1.0.0]

- **Final Design:**  
  [Link to updated UML Diagrams]

- **API Documentation:**  
  [Link to Swagger / OpenAPI]

- **Deployed Web App:**  
  [Live Web Application URL]

- **Mobile Release:**  
  [Link to GitHub Release with `.apk`]

---

## 3. Project Review

### 3.1 Executive Summary

The third customer milestone focused on refinement, stabilization, and full integration of core features delivered throughout the semester. During this phase, the team finalized healthiness and easiness scoring mechanisms, completed ingredient measurement unit support across platforms, resolved critical UI and functional bugs, and prepared the system for final demonstration and release.

All milestone objectives were completed successfully, resulting in a stable, feature-complete system deployed across web and mobile platforms.

---

### 3.2 Project Status Summary

**Overall Status:** Completed

- Backend, frontend web, and mobile applications are fully integrated
- All Final Milestone issues are closed
- Demo scenarios and documentation are finalized

---

### 3.3 Deliverable Status

| Deliverable | Status |
|------------|--------|
| Core Features | Completed |
| UI / UX Refinements | Completed |
| Backend Integration | Completed |
| Mobile Application | Completed |
| Documentation & Wiki | Completed |
| Testing & Bug Fixes | Completed |

---

### 3.4 Final Release Notes

- Implemented Healthiness & Easiness scoring end-to-end (backend, web, mobile)
- Added metric & imperial ingredient measurement units
- Improved calorie analytics with portion-aware charts
- Fixed mobile graph issues and UI inconsistencies
- Polished frontend layouts and recipe detail pages
- Stabilized system via integration and dev merges

---

### 3.5 Process Improvements

- Better issue–PR traceability for final milestone features
- Earlier integration testing reduced late-stage conflicts
- Demo-driven development improved feature clarity

---

### 3.6 Final Milestone Demo Reflections

The final demo successfully showcased:
- Healthiness & easiness score calculation and display
- Measurement unit handling (cup, tbsp, tsp, imperial)
- Responsive UI across mobile and web
- Stable calorie chart analytics

The system performed reliably with no blocking issues.

---

### 3.7 What Could Have Been Done Differently

- Earlier user testing could have revealed UI bugs sooner
- Some backend discussions (scoring logic) could have been finalized earlier to reduce iteration

---

## 4. Progress Based on Teamwork

### 4.1 Team Contribution Summary

| Team Member | Contributions (Summary) | Major PRs / Issues |
|------------|-------------------------|-------------------|
| Kerem Kurt | Mobile scoring, analytics, hotfixes, coordination | PR #610, #604, #603 |
| Yiğit Memçer Oktay | Mobile measurement units, UI polish | PR #607, #595 |
| Poyraz Oğlu Yiğit | Frontend layout, recipe page fixes | PR #608, #609 |
| Burak Korkmaz | Backend integration, measurement units, dev merges | PR #591, #606 |
| Hasan Arda Güneş | Backend healthiness & easiness logic | PR #605, #584 |
| Kerem Bozkurt | Web easiness score & voting system | PR #602, #598 |
| Duran Altın | Web measurement units (end-to-end), frontend integration | PR #597 |

---

### 4.2 Status of Requirements

- **Completed:**  
  Healthiness Score, Easiness Score, Measurement Units, Calorie Analytics, UI Refinements

- **In Progress:**  
  None

- **Not Started:**  
  None

---

### 4.3 API Endpoints

**API Documentation:**  

# 4.3 API Endpoints

## API Documentation


The documentation covers **all endpoints in the final release** and is fully consistent with the **Final SRS**. No deprecated endpoints are exposed.

---

## Base URL

```
https://heath.engineer/api/recipe
```

All authenticated requests must include:

```
Authorization: Bearer <token>
```

---

## Sample Usage Scenarios

The following scenarios demonstrate **non-trivial workflows** involving business logic. At least two scenarios reflect **new functionality added after Milestone 2** (easiness rating aggregation and healthiness scoring).

---

### Scenario 1: Create a Recipe with Ingredients and Measurement Units

**Scenario Description**
A user creates a new recipe including structured ingredients with measurement units and pricing information.

**Endpoint**

```
POST /create
```

**Request**

```bash
curl -X POST "https://heath.engineer/api/recipe/create" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Healthy Oat Pancakes",
    "instructions": [
      "Mix all dry ingredients",
      "Add milk and eggs",
      "Cook on a non-stick pan"
    ],
    "ingredients": [
      {
        "name": "Flour",
        "amount": 2,
        "unit": "cup"
      },
      {
        "name": "Egg",
        "amount": 2,
        "unit": "piece"
      }
    ],
    "tag": "breakfast",
    "type": "healthy",
    "photo": "https://example.com/pancake.jpg",
    "price": 4.50
  }'
```

**Response**

```json
{
  "message": "OK"
}
```

---

### Scenario 2: Rate Recipe Easiness and Aggregate Community Feedback *(Post–Milestone 2)*

**Scenario Description**
A logged-in user rates how easy a recipe is to prepare; the system stores the rating and updates the recipe’s aggregated easiness score.

**Endpoint**

```
POST /rate-easiness
```

**Request**

```bash
curl -X POST "https://heath.engineer/api/recipe/rate-easiness" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "recipeId": 42,
    "easinessRate": 4
  }'
```

**Response**

```json
{
  "message": "OK"
}
```

---

### Scenario 3: Retrieve Combined Healthiness and Easiness Scores *(Post–Milestone 2)*

**Scenario Description**
A client application calculates a recipe’s overall quality by combining its computed healthiness score with the community-averaged easiness rating.

**Step 1 – Get Healthiness Score**
**Endpoint**

```
GET /healthiness-score
```

**Request**

```bash
curl -X GET "https://heath.engineer/api/recipe/healthiness-score?recipeId=42"
```

**Response**

```json
82.0
```

**Step 2 – Get Average Easiness Rate**
**Endpoint**

```
POST /average-easiness-rate
```

**Request**

```bash
curl -X POST "https://heath.engineer/api/recipe/average-easiness-rate" \
  -H "Content-Type: application/json" \
  -d '{
    "recipeId": 42
  }'
```

**Response**

```json
{
  "averageEasinessRate": 4.3
}
```

**Combined Client-Side Result**

```json
{
  "healthiness": 82,
  "easiness": 4.3
}
```

---

## Additional Supported Endpoints

### Get Easiness Rate by Logged-in User

```
GET /get-easiness-rate-by-user?recipeId={id}
```

### Get Recipe Details

```
GET /get?recipeId={id}
```

These endpoints are fully documented in the Swagger UI and conform to the Final SRS.


---

## 5. Individual Contributions

### Duran Altın (Frontend Web)

**Responsibilities**
- Measurement units integration
- Recipe detail & creation consistency

**Main Contributions**
- End-to-end support for new measurement units

**Pull Requests**
- PR #597 – Measurement unit support

---

## 6. Final Software Release & Setup

- **Release Tag:** `customer-milestone-3_cmpe451-fall2025`
- **Live Deployment:** [URL]
- **README:** [Link to README.md]
- **Docker Setup:** [Link to docker-compose.yml]
- **Mobile APK:** [GitHub Release Asset Link]
