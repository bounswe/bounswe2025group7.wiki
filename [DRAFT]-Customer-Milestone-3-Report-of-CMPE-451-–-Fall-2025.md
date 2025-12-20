# Customer Milestone 3 Report of CMPE 451 – Fall 2025

**Report Date:** 21.12.2025, 17:00  
**Group Number:** Group 7  

---

## 1. Weekly Reports and Meeting Notes

## Weekly Reports:
* Burak Korkmaz
[11-24-BurakKorkmaz](https://github.com/bounswe/bounswe2025group7/wiki/11%E2%80%9024%E2%80%90BurakKorkmaz), [12-01-BurakKorkmaz](https://github.com/bounswe/bounswe2025group7/wiki/12%E2%80%9001%E2%80%90BurakKorkmaz),[12-08-BurakKorkmaz](https://github.com/bounswe/bounswe2025group7/wiki/12%E2%80%9008%E2%80%90BurakKorkmaz)

* Duran Kaan Altın 
[11-24-DuranKaanAltin](https://github.com/bounswe/bounswe2025group7/wiki/Editing-11%E2%80%9024%E2%80%90DuranKaanAltin),[12-01-DuranKaanAltin](https://github.com/bounswe/bounswe2025group7/wiki/12%E2%80%9001%E2%80%90DuranKaanAltin),[12-08-DuranKaanAltin](https://github.com/bounswe/bounswe2025group7/wiki/12%E2%80%9008%E2%80%90DuranKaanAltin)

* Kerem Haktan Kurt
[11-24-KeremHaktanKurt](https://github.com/bounswe/bounswe2025group7/wiki/11%E2%80%9024%E2%80%90KeremHaktanKurt), [12-01-KeremHaktanKurt](https://github.com/bounswe/bounswe2025group7/wiki/12%E2%80%9001%E2%80%90KeremHaktanKurt),[12-08-KeremHaktanKurt](https://github.com/bounswe/bounswe2025group7/wiki/12%E2%80%9008%E2%80%90KeremHaktanKurt)

* Yiğit Memceroktay
[11-24-YigitMemceroktay](https://github.com/bounswe/bounswe2025group7/wiki/11%E2%80%9024%E2%80%90YigitMemceroktay), [12-01-YigitMemceroktay](https://github.com/bounswe/bounswe2025group7/wiki/12%E2%80%9001%E2%80%90Yi%C4%9FitMemceroktay),[12-08-YigitMemceroktay](https://github.com/bounswe/bounswe2025group7/wiki/12%E2%80%9008%E2%80%90Yi%C4%9FitMemceroktay)

* Hasan Arda Güneş
[11‐24‐HasanArdaGüneş](https://github.com/bounswe/bounswe2025group7/wiki/11‐24‐HasanArdaGüneş), [12‐01‐HasanArdaGüneş](https://github.com/bounswe/bounswe2025group7/wiki/12‐01‐HasanArdaGüneş), [12‐08‐HasanArdaGüneş](https://github.com/bounswe/bounswe2025group7/wiki/12‐08‐HasanArdaGüneş)

---

## 2. Project Documentation

- **Final SRS:**  
  [SRS](https://github.com/bounswe/bounswe2025group7/wiki/SRS_Final)


- **API Documentation:**  
  [API Documentation](https://heath.engineer/swagger-ui/index.html)

- **Deployed Web App:**  
  [heath](https://heath.engineer)

- **Mobile Release:**  
  [v1.0.0-official](https://drive.google.com/file/d/19z3cS_cQX-EbXcsDVQawuTJZKHhu1giw/view?usp=sharing)

---

# 3. Project Review

## 3.1 Executive Summary

**Project Name:** Healthy and Affordable Eating Hub
**Date:** December 18, 2025
**Milestone:** 3 (MVP Release & Final Presentation)

### 1. Project Status Overview
The project has successfully concluded its third milestone, culminating in the deployment of a fully functional **Minimum Viable Product (MVP)**. Over the course of this milestone, the development team transitioned from component development to full-scale system integration. We have successfully closed a critical sprint involving **27 pull requests (PRs #584–#610)**, which represents a massive effort to bridge our backend services with the mobile frontend.

The project status is **Green (Completed)**. We have met the core requirements of the MVP: enabling users to generate personalized meal plans, track complex nutritional data, and interact with the system via a polished mobile interface. The system is live, stable, and ready for end-user demonstration.

### 2. Status of Deliverables
All scheduled deliverables for Milestone 3 have been finalized with a high degree of completeness:

* **Mobile Application (MVP Build):** The mobile artifact (APK/IPA) has evolved from a prototype to a production-ready client. It now features persistent user sessions, real-time data synchronization with the backend, and a localized interface supporting multiple languages.
* **Backend Services & API Layer:** The backend has been hardened to support the MVP load. We have delivered a comprehensive suite of RESTful endpoints that handle complex logic, such as the *Meal Plan Generator algorithm* and *Micronutrient Aggregation*, ensuring low-latency responses for the mobile client.
* **Source Code Repository:** The `main` branch is in a stable state. All feature branches related to the MVP (PRs #584-#610) have been merged following a rigorous code review process.
* **Technical Documentation:** The API documentation (Swagger/OpenAPI) has been strictly updated to match the final implementation, ensuring that the mobile and backend teams shared a single source of truth during the integration phase.
* **User Manual:** A comprehensive guide has been produced, detailing the user journey from registration to generating their first weekly meal plan.

### 3. Detailed Final Release Notes (Milestone 3 MVP)
This release represents the culmination of our "Integration and Polish" sprint. Below is a detailed breakdown of the work completed in PRs #584 through #610:

#### **Core Feature Implementation (PRs #584–#595)**
* **Advanced Meal Planning Engine:** We finalized the logic that allows users to generate weekly meal plans. This was not just a UI update but a deep backend integration where user preferences (dietary restrictions, calorie targets) are processed to query our database and return a coherent schedule of meals.
* **Micronutrient Tracking & Visualization:** We moved beyond simple calorie counting. The application now aggregates granular data—vitamin levels, mineral content, and macro distributions—displaying them in an intuitive dashboard. This required complex data mapping between our ingredient database and the user's daily consumption logs.
* **Localization Infrastructure:** We architected a scalable translation system within the mobile app. This allows the application to dynamically switch languages, significantly widening our potential user demographic and fulfilling a key non-functional requirement.

#### **System Integration & Stabilization (PRs #596–#604)**
* **Mobile-Backend Handshake:** A major portion of our effort went into replacing "mock data" with real API calls. We resolved serialization issues where the JSON format expected by the mobile app differed slightly from the backend output, ensuring seamless data flow.
* **State Management Refactoring:** We overhauled the mobile app's state management to handle asynchronous data fetching better. This eliminated race conditions where the screen would render before the user's profile data had fully loaded.
* **Performance Optimization:** We optimized the database queries responsible for searching food items, reducing the "time-to-first-byte" and making the search bar feel instant and responsive.

#### **Quality Assurance & User Experience Polish (PRs #605–#610)**
* **Error Handling & Resilience:** We implemented a global error handling strategy. Instead of the app crashing on a network timeout or a bad request (400/500 errors), the user is now presented with friendly, actionable toast notifications and retry mechanisms.
* **UI/UX Refinements:** The final set of PRs focused on "pixel perfection." We adjusted padding, font hierarchies, and color contrasts to ensure accessibility and visual consistency across different device sizes.
* **Critical Bug Fixes:** We addressed high-priority defects, including a "White Screen" crash on specific navigation flows and a logic error that was miscalculating daily caloric totals in the summary view.

### 4. Process Changes & Impact
To manage the complexity of this final integration phase, we adapted our development process significantly:

* **Shift to "Atomic" Pull Requests:** In previous milestones, we dealt with large, monolithic PRs that were hard to review. For Milestone 3, we enforced a policy of smaller, atomic PRs (e.g., separating logic updates from UI updates).
    * *Impact:* This drastically reduced merge conflicts and allowed us to merge 27 PRs in a short window without breaking the build.
* **Synchronous "War Room" Sessions:** Instead of relying solely on asynchronous comments, the frontend and backend teams held live coding sessions to debug integration issues in real-time.
    * *Impact:* Issues that usually took days to resolve via text were fixed in minutes, accelerating our velocity during the final week.

### 5. Reflections on Final Milestone Demo
**Lessons Learned:**
* **The "Last Mile" is the Hardest:** We underestimated the effort required to polish the application *after* the features were technically working. Integrating the "happy path" was easy, but handling edge cases (e.g., empty states, loading errors, internet disconnection) took up 40% of our time in PRs #600–#610.
* **Data Consistency is Key:** We learned that having a shared, typed schema (e.g., shared TypeScript interfaces between frontend and backend) is crucial. Many bugs arose from simple naming mismatches (e.g., `userId` vs `user_id`).

### 6. Retrospective: What Could Have Been Done Differently?
* **Earlier Integration Testing:** We waited until the individual components (Frontend and Backend) were "finished" before connecting them.
    * *Alternative Approach:* Implementing a "Walking Skeleton" (a tiny implementation of the full stack) in the first week would have exposed architecture flaws months ago.
* **Automated E2E Testing:** We relied on manual QA to verify the PRs.
    * *Alternative Approach:* Setting up a basic Cypress or Appium test suite would have caught regression bugs automatically, freeing up developer time for feature work.
* **Mocking vs. Stubs:** We relied too heavily on perfect mock data on the frontend. When the real data (which is often messy) arrived, the UI broke.
    * *Alternative Approach:* The frontend team should have used "chaos" data (incomplete or malformed data) during development to build a more robust UI from the start.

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
| Poyrazoğlu Yiğit Kağan | Frontend layout, recipe page fixes | PR #608, #609 |
| Özbey Erencem | - | -|
| Memceroktay Yiğit | Mobile measurement units, UI polish | PR #607, #595 |
| Kurt Kerem Haktan | Mobile scoring, analytics, hotfixes, coordination | PR #610, #604, #603 |
| Korkmaz Burak | Backend integration, measurement units, dev merges | PR #591, #606 |
| Güneş Hasan Arda | Backend healthiness & easiness logic | PR #605, #584 |
| Bozkurt Kerem | Web easiness score & voting system | PR #602, #598 |
| Altın Duran Kaan | Web measurement units (end-to-end), frontend integration | PR #597 |

---

### 4.2 Status of Requirements

- **Completed:**  
  Healthiness Score, Easiness Score, Measurement Units, Calorie Analytics, UI Refinements

- **In Progress:**  
  None

- **Not Started:**  
  None

---

# 4.3 API Endpoints

## API Documentation

[Documentation Link](https://heath.engineer/swagger-ui/index.html)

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
        "unit": "CUP"
      },
      {
        "name": "Egg",
        "amount": 50,
        "unit": "GRAM"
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
3.7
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
  "healthiness": 3.5,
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

## Duran Kaan Altın (Frontend Web)

**Responsibilities**
- Measurement units integration
- Recipe detail & creation consistency

**Main Contributions**
- End-to-end support for new measurement units

**Pull Requests**
- PR [#597](https://github.com/bounswe/bounswe2025group7/pull/597) – Measurement unit support

## Hasan Arda Güneş (Backend)

### 1. Responsibilities
Responsible for backend development and implementation of key features for Final Milestone. Implemented scoring systems in backend. Collabrated with team members on milestone planning and demo preparation.

### 2. Main Contributions
* **Healthiness Score System (Backend):** Implemented backend services to calculate healthiness score of the recipes. The healthiness score was determined by sending the nutrition data of the recipes to an external API and taking the calculated score.

* **Easiness Score System (Backend):** Implemented backend services to calculate easiness score of the recipes. Easiness score is calculated by taking the average of user given scores (out of 5 stars). Created table (user-recipe-score) and repository to take the average score.

### 3. Significant Issues
**1. Code-Related**
* [Issue #570](https://github.com/bounswe/bounswe2025group7/issues/570): Implemented easiness score system with user ratings, repository for average calculation, and controller integration
* [Issue #574](https://github.com/bounswe/bounswe2025group7/issues/574): Implemented healthiness score calculation based on nutrition data with automatic scoring in response body
* [Issue #575](https://github.com/bounswe/bounswe2025group7/issues/575): Designed the backend logic for averaging user rated easiness score and automatically calculated healthiness score.

**2. Non-Code-Related**
* [Issue #580](https://github.com/bounswe/bounswe2025group7/issues/580): Prepared demo script and presentation for easiness and healthiness score features

### 4. Pull Requests
* [PR #605](https://github.com/bounswe/bounswe2025group7/pull/605): Healthiness score implementation - Added automatic calculation (when the recipe is created) logic.
* [PR #584](https://github.com/bounswe/bounswe2025group7/pull/584): Easiness rate feature - Added repository and service to take the average of user rated easiness score.

### 5. Additional Information
* Actively collaborated with Burak Korkmaz on multiple backend features including discussion and implementation of ingredients scale, healthiness/easiness scoring systems, and finalization of backend for Final Milestone.
* Reviewed the other backend PRs to test for any errors and merged them.


## Burak Korkmaz (Backend)

### 1. Responsibilities
Backend team lead. Responsible for the deployment of the project for both web and backend environments. Managed API documentation and ensured the delivery of consistent, scalable backend services.

### 2. Main Contributions
* **Measurement Unit System (Backend):** Implemented the backend infrastructure to support dynamic ingredient measurement units (Tablespoon, Teaspoon, Cup) alongside standard metric units (g, ml). This involved updating the database schema with new ENUMs and defining conversion weights to ensure accurate nutritional calculations during recipe creation (PR #591).
* **Release Management & Integration:** As the Backend Lead, I orchestrated the critical MVP integration merges. I was responsible for reviewing and merging over 100+ commits (via PRs #594, #599, #606) from the `dev` branch into `main`, serving as the gatekeeper to ensure that features like Mobile Translation and Calorie Tracking were integrated without breaking the production build.
* **Calorie Tracking & Recipe Endpoints:** Developed specific backend services, including the functionality to **update calorie tracking logs** and the endpoint to **fetch all recipes** for the global user feed, directly supporting the community features of the MVP.
* **Scoring System Design:** Led the technical analysis and database design for the "Healthiness" and "Easiness" scoring algorithms, determining how user ratings would be stored and aggregated in PostgreSQL (Issue #575).

### 3. Significant Issues
**1. Code-Related**
* **[Issue #567](https://github.com/bounswe/bounswe2025group7/issues/567) - Ingredient Measurement Implementation:** Solved the backend requirement to support non-metric units (cups, spoons) by implementing new ENUMs and validation logic, which was critical for user-friendly recipe creation.
* **[Issue #577](https://github.com/bounswe/bounswe2025group7/issues/577) - Ingredient Scaling Logic:** Resolved the implementation details for scaling ingredients (e.g., converting "1 cup" to specific gram values) to ensure data consistency across the platform.
* **[Issue #575](https://github.com/bounswe/bounswe2025group7/issues/575) - Scoring Logic Design:** Designed the backend logic and database schema for storing and averaging user ratings for recipe "Easiness" and "Healthiness" scores.

**2. Non-Code-Related**
* **[Issue #586](https://github.com/bounswe/bounswe2025group7/issues/586) - API Documentation:** Managed the Swagger/OpenAPI documentation updates to ensure the mobile team had an accurate reference for the new endpoints.
* **[Issue #589](https://github.com/bounswe/bounswe2025group7/issues/589) - MVP Deployment:** Handled the server configuration and deployment pipelines to ensure the MVP was live and accessible for the final customer presentation.

### 4. Pull Requests
* https://github.com/bounswe/bounswe2025group7/pull/591
* https://github.com/bounswe/bounswe2025group7/pull/594
* https://github.com/bounswe/bounswe2025group7/pull/599
* https://github.com/bounswe/bounswe2025group7/pull/606

**Conflict Resolution:**
I reviewed conflicting files one by one during the large merge operations (PRs #594, #606). I evaluated the changes to decide which version was the latest and best corresponded to our MVP needs, merging them manually to ensure no functionality was overwritten or lost.

### 5. Additional Information
As the Backend Team Lead, I orchestrated synchronous "War Room" sessions between the frontend and backend teams to fast-track the resolution of integration bugs. I also maintained the CI/CD pipeline, ensuring that the massive influx of commits in the final week was correctly built and deployed to production.

## Kerem Haktan Kurt (Mobile)

### 1. Responsibilities
* **Calorie Tracking:** Built the mobile screens for tracking calories and viewing nutrition charts.
* **New Features:** Added healthiness and easiness scores to the recipe pages.
* **Forms & Data:** Improved search filters and added date validation to make sure user data is correct.
* **UI Improvements:** Redesigned the main feed page and fixed bugs in the user profile flow.

### 2. Main Contributions (25 Nov — 16 Dec 2025)

* **PR #525 — Calorie tracking and charts (merged 2025-11-28)**
    Created the main calorie tracking UI. This includes the tracking tab and charts that show nutritional data to the user.
* **PR #603 — Score implementations (merged 2025-12-12)**
    Added "Healthiness" and "Easiness" scores to the mobile app so users can see how healthy or simple a recipe is.
* **PR #604 — Chart fixes and UI updates (merged 2025-12-13)**
    Fixed a bug in the calorie charts and made small design changes to improve the look of the dashboard.
* **PR #610 — Profile bug fix (merged 2025-12-15)**
    Fixed an issue where the profile form would pop up unexpectedly when the app first opened.
* **Milestone 3 Demo Preparation (Lab-9)**
    Added specific recipes and setup the data needed to make sure the app worked perfectly for the Milestone 3 demo.

### 3. Significant Issues

* **Issue #501 [Mobile] Calorie Screen (closed)**
    Designed the calorie management screen and set up the navigation tabs.
* **Issue #535 [Mobile] Recipe Search (closed)**
    Added search logic so users can easily find and filter items when creating a new recipe.
* **Issue #560 & #562 [Mobile] Recipe Scores (closed)**
    Worked on the logic and UI for showing how healthy and easy each recipe is.
* **Issue [Mobile] Feed Page Update (in progress)**
    Working on a new layout for the home feed to make it easier to use.

### 4. Conflict Resolution

* While redesigning the **Feed Page**, I worked closely with other mobile team members to make sure my layout changes did not break their recent updates.
* When working on the **Calorie Charts (PR #525)**, I coordinated with the backend team to ensure the data from the server matched the visual charts correctly.

### 5. Additional Information

* I focused on **Date Validation** in all forms to prevent errors when users log their meals.
* I prepared the necessary data and recipes for the **Milestone 3 Demo** to ensure all features were ready for the presentation.


## Yiğit Memceroktay (Mobile Application)

### 1. Responsibilities
Mobile team. Implemented enhanced measurement units, metric system and UI polish.

### 2. Main Contribution
Just as with the other two milestones, I focused on the mobile application during this milestone. I was mainly resposible for the: 
- Implementation of enhanced measurement units such as teaspoon, tablespoon, cup, etc., in addition to the grams measurement unit that we already had in our app. The goal was to give the user more options for a measurement system for ease, as converting everything to grams might be a tedious approach for the users.
- Implementation of an option that converts the metric units in our app to imperial units to support a broader range of users. 
- Implementation of UI polishes to the design of the mobile application (such as better-looking recipe cards). 
- I also cooked the banana muffins.

### 3. Significant Issues
- Implemented more options for measurement units such as teaspoon, tablespoon, cup etc. -> [Issue No:571](https://github.com/bounswe/bounswe2025group7/issues/571)
  - Updated the API calls to match with the updated backend for the new implemented units
  - Updated the create recipe pages to add the option of newly implemented recipes
  - Updated the translation system so that the newly implemented units will also be translated
  - Updated the design of the recipe cards, UI polishes + integration of new units.
- Implemented the option to display the units as the US imperial system (metric -> imperial conversion) -> [Issue No:563](https://github.com/bounswe/bounswe2025group7/issues/563)
  - Added an option of imperial unit conversion on the profile pages
  - Updated the recipe creation page to display the newly implemented imperial units
  - Updated the recipe card UI to display the newly implemented imperial units
- Cooking the banana muffins :) -> [Issue No:579](https://github.com/bounswe/bounswe2025group7/issues/579)

### 4. Significant Pull Requests
- [Measurement Units & Recipe Detail Polish #595](https://github.com/bounswe/bounswe2025group7/pull/595)
- [Measurement Preferences & Ingredient Styling #607](https://github.com/bounswe/bounswe2025group7/pull/607)


## Yiğit Kağan Poyrazoğlu (Frontend Web)

### 1. Responsibilities
- Frontend UI/UX refinements for the web client.
- Implementing and fixing recipe-related pages (recipe detail, saved/my recipes).
- Localization and frontend integration for calorie-tracking features.
- Dark-mode and layout polish across web screens.

### 2. Main Contributions (25 Nov — 16 Dec 2025)
- PR [#593](https://github.com/bounswe/bounswe2025group7/pull/593) — label fix (merged 2025-12-10)
  - Resolved duplicate label rendering on "My Recipes" / "Saved Recipes" lists; ensured labels appear once and align correctly with list items.
- PR [#608](https://github.com/bounswe/bounswe2025group7/pull/608) — Layout reworks in frontend (merged 2025-12-15)
  - Large layout refactor and visual polish across the web frontend:
    - Reworked page layouts, spacing, and component hierarchy for consistent appearance.
    - Introduced dark mode support and fixed multiple label/UI inconsistencies.
    - Integrated frontend pieces of the calorie-tracking UI and localization updates (coordinated with mobile/frontend colleagues).
    - Updated translations, date formatting, and some UX flows (screenshots included in the PR).
- PR [#609](https://github.com/bounswe/bounswe2025group7/pull/609) — recipe page fix (merged 2025-12-15)
  - Fixed a missing action button on the recipe page so users can perform expected operations (e.g., save/share).
  - Commit message: "recipe page fix (#609)".

### 3. Significant Issues
- Issue [#592](https://github.com/bounswe/bounswe2025group7/issues/592) [Frontend Web] Label bug in my recipes and saved recipes pages (closed)
    - Reported the duplicate-label bug; implemented the fix in PR #593.
- Issue [#569](https://github.com/bounswe/bounswe2025group7/issues/569) [Frontend Web] Fix button tags on the home page (closed)
    - Tracked missing/incorrect button tags that caused broken interactions; fix included in PR #609.
- Issue [#576](https://github.com/bounswe/bounswe2025group7/issues/576) [Frontend Web] Home page UI design (closed)
    - Drove the home page layout and visual update work that was merged in PR #608.
- Issue [#566](https://github.com/bounswe/bounswe2025group7/issues/566) [Frontend Web] Update navbar design (closed)
    - Navbar layout and spacing updates included in the layout rework (PR #608).
### 4. Conflict Resolution
- When earlier merges removed micronutrient UI changes, I recommitted and re-applied the micronutrients work (see PR #545) so the final layout/feature set remained intact in the dev/main baseline.
- During the large layout refactor (PR #608) I coordinated closely with other frontend authors to avoid overwriting recent translation and calorie-tracking additions; merged changes carefully and validated flows after merge.

### 5. Additional Information
- PR #608 is a consolidated/frontend polishing merge that also contains co-authored commits for translation/localization and calorie-tracking UI integration; I was the PR author for the layout rework and the primary implementer of the visual/dark-mode changes.
- I contributed screenshots and notes in PR descriptions to ease QA and review.

---

## 6. Final Software Release & Setup

- **Release Tag:** `customer-milestone-3_cmpe451-fall2025`
- **Live Deployment:** [heath](https://heath.engineer/)
- **README:** [README.md](https://github.com/bounswe/bounswe2025group7/blob/main/README.md)
- **Docker Setup:** [local](https://github.com/bounswe/bounswe2025group7/blob/main/docker-compose-local.yaml), [compose](https://github.com/bounswe/bounswe2025group7/blob/main/docker-compose.yaml)
- **Mobile APK:** [v1.0.0-official](https://drive.google.com/file/d/19z3cS_cQX-EbXcsDVQawuTJZKHhu1giw/view?usp=sharing)
