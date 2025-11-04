## Lab 5 — MVP Implementation & Planning

- Course: CMPE451 — Software Engineering
- Team: bounswe2025group7 (HeatH — Affordable & Healthy Eating Hub)
- Date: 21 November 2025

---

### 1. Goals and Objectives for MVP

#### MVP Goals

Our next milestone focuses on personalization, accessibility, and inclusivity through the following objectives:
- **1.Full Translation of All Features**
  - Extend multilingual support (English ↔ Turkish) for all frontend, backend, and mobile components using dynamic i18n files.	
- **2.Calorie Tracking System**
  - Enable users to log meals, calculate daily intake, and visualize calorie data integrated with the FatSecret API.
- **3.Meal Planning Module**
  - Allow users to plan weekly meals aligned with calorie goals and dietary preferences.
- **4.Recipe Badges (Optional)**
  - Display badges such as “Vegan,” “Lactose-Free,” and “High-Protein” for improved user awareness.

#### Justification

These goals address instructor feedback emphasizing health tracking and personalization. Translation and accessibility improvements strengthen inclusivity and align with W3C and WCAG standards.

---

### 2. Implementation Plan

#### 2.1 Critical Points

| Feature | Description | Criticality |
|----------|--------------|-------------|
| Translation System | Dynamic language switching | High |
| Calorie Tracker | Core logic for calorie calculations and visualization | High |
| Meal Planner | Database model and UI for weekly meal scheduling | High |
| Recipe Badges | Schema extension for health and allergen labels | Medium |

These features were identified based on user stories, FatSecret API dependencies, and previous milestone feedback.

---

#### 2.2 Issue Tracking

Issues will be under three main activities; Backend, Web and Mobile. All features will be under the according activity.

---

#### 2.3 Execution Practice
-	Methodology: Agile–Scrum (2-week sprints)
-	Workflow: feature branch → pull request → code review → merge → deploy
-	Tools: GitHub Actions (build, test, deploy automation)
-	Coordination: Api-docs for backend/frontend alignment
-	Testing: Unit, integration, and manual acceptance tests at each sprint end

---

#### 2.4 Progress Tracking

| Mechanism | Description |
|------------|-------------|
| GitHub Insights | Tracks commit frequency and issue resolution |
| CI/CD Reports | Automated test coverage results |
| Burndown Charts | Sprint task progress tracking |
| Milestone Reviews | Weekly instructor feedback checkpoint |

**Progress Snapshot:**
-	Semantic Search — Completed
-	Accessibility — Completed
-	Translation — 70% Complete
-	Calorie Tracking — In Development
-	Meal Planning — Planned
-	Recipe Badges — Pending Schema Design

---

### 3. Lessons Learned and Mitigation

| Challenge | Lesson Learned | Mitigation |
|------------|----------------|-------------|
| Integration delays | Need clearer API contracts | Introduced Swagger validation before merge |
| Late accessibility checks | Should start earlier | Added WCAG validation to CI pipeline |
| Unclear issue ownership | Needed explicit roles | Each issue now assigned with responsible developer |

These steps improved collaboration, test consistency, and delivery speed.

---

### 4. Testing Strategy

#### Frameworks and Coverage

| Platform | Framework | Coverage Tool | Current Coverage |
|-----------|------------|----------------|------------------|
| Backend | JUnit | Jacoco | ~62% |
| Frontend | Jest | Istanbul | ~55% |
| Mobile | Mocha | Expo Jest | ~40% |

#### Focus Areas
-	Calorie tracking logic and language switch
-	Black-box and white-box testing for all core modules
-	Regression tests run automatically on every CI/CD pipeline build

#### Example Test Case

| Field | Description |
|--------|-------------|
| Test ID | TC_MVP_01 |
| Name | Calorie total update |
| Module | Nutrition Service |
| Precondition | User logged in with saved meals |
| Steps | Log a new meal → refresh dashboard |
| Expected Result | Total calorie count updates correctly |
| Actual Result | Pass |
| Automated | Yes |


---

### 5. Acceptance Test Plan

Purpose: Validate that the MVP meets user and stakeholder expectations.

| User Story | Acceptance Criteria | Validation Method |
|-------------|----------------------|-------------------|
| Switch language | All visible text changes correctly | Manual UI test |
| Log meal | Calorie total updates immediately | Integration test |
| Weekly meal plan | Create, edit, and delete plans successfully | End-to-end test |
| Recipe badges | Correct badges displayed | JSON-LD validation |
| Accessibility | Meets WCAG AA compliance | Automated + manual audit |

Acceptance Benchmarks
-	All acceptance tests pass on both web and mobile
-	Translation and calorie tracking fully functional
- JSON-LD and ActivityStreams interoperability maintained

---

### 6. Next Steps
-	Complete translation coverage (100%)
-	Finalize calorie tracking schema and endpoints
-	Implement weekly meal planning UI/UX
-	Conduct mid-sprint test coverage report
-	Prepare acceptance testing demo and documentation

---

#### **Team Members**

- @duran0

---