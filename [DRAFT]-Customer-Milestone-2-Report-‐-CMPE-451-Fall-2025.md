# 📘 **Customer Milestone 2 Report - CMPE 451 Fall 2025**

## **1. Summary of Customer Feedback & Reflections**
During Customer Milestone 1, feedback focused on improving:
- Stability of the web and mobile applications
- Semantic correctness and accessibility of UI
- ActivityStreams/JSON-LD compliance
- Multilingual support (Turkish, English, and Japanese)
- Nutrition and calorie tracking accuracy
- Testability and reproducibility of the system
- Deployment consistency (Docker requirement)

### **Reflections on Milestone 2**
Based on this, our team redesigned the sprint plan and focused on **three pillars**:
1. **Reliability and Standards Compliance**
   - Added full JSON-LD contexts to recipe and user interaction features
   - Ensured semantic properties match W3C ActivityStreams vocabulary
   - Implemented i18n across web and mobile
2. **Feature Maturity**
   - Calorie tracking implemented across backend, web, and mobile
   - Micronutrients added to recipe detail pages
   - Search and filtering optimized
   - Translations added for **EN–TR–JP**
   - Currency conversion implemented based on the language for recipes.
   - Recipe retrieval endpoints improved
   - Mobile UI overhaul for clarity and accessibility
3. **Testing Coverage Improvement**
   - Unit tests implemented for Like, Comment, SavedRecipe, InterestForm
   - Calorie tracking backend tests added
   - Mobile test suite expanded
   - Integration tests stabilized

This milestone represents moving from **prototype → functioning MVP** with better stability, semantic correctness, and multi-platform readiness.

## **2. List & Status of Project Deliverables**
| Deliverable | Status | Notes |
|------------|--------|-------|
| Weekly reports, meeting notes | Completed | Documented in the GitHub Wiki section ([#481](https://github.com/bounswe/bounswe2025group7/issues/481), [#468](https://github.com/bounswe/bounswe2025group7/issues/468), etc.) |
| Updated use cases | Completed | Use cases for Calorie Tracking ([#506](https://github.com/bounswe/bounswe2025group7/issues/506)), Micro Nutrients ([#505](https://github.com/bounswe/bounswe2025group7/issues/505)), Translation ([#504](https://github.com/bounswe/bounswe2025group7/issues/504)) |
| Main feature implementations (MVP) | Completed | Backend + Web + Mobile integration |
| Unit and integration tests | In Progress / Partial | Most core services tested; UI tests ongoing |
| Pre-release version 0.2.0-beta | Completed | Dockerized web + Dockerized mobile required |
| Documentation & wiki updates | Completed | Use cases, demo outline, weekly reports |
| Deployment (GCP) | Completed | Redeploy tasks ([#515](https://github.com/bounswe/bounswe2025group7/issues/515)) |

## **3. Evaluation of Status & Impact on Project Plan**
### **Completed Deliverables Impact**
- Calorie tracking across systems significantly strengthens MVP value.
- Multilingual support (EN–TR–JP) aligns with inclusivity goals.
- Unit testing increased stability and confidence in merging features.
- Semantic correctness via JSON-LD + ActivityStreams positions the app well for interoperability.

### **In-progress Deliverables Impact**
- Some mobile UI refinements and backend refactoring still pending.
- More E2E testing required for demo readiness.
- API contract documentation must be expanded for customer expectations.

### **Risk Areas**
- Deployment reproducibility (mobile Docker image) must be validated.
- Multilingual UI needs broader test coverage.
- Nutrition endpoints require stricter validation.

## **4. Evaluation of Tools & Processes**
### **Tools Used**
- GitHub Projects, Issues, PRs
- GitHub Actions
- Docker & Docker Compose
- PostgreSQL + MongoDB + Spring Boot
- React & React Native
- Jest, JUnit, Expo Jest
- JSON-LD + W3C ActivityStreams

### **Process Evaluation**
- Branching strategy improved after early merge conflicts.
- PR review culture strengthened ([#551](https://github.com/bounswe/bounswe2025group7/issues/551), [#537](https://github.com/bounswe/bounswe2025group7/issues/537), [#539](https://github.com/bounswe/bounswe2025group7/issues/539), [#529](https://github.com/bounswe/bounswe2025group7/issues/529), [#513](https://github.com/bounswe/bounswe2025group7/issues/513), [#530](https://github.com/bounswe/bounswe2025group7/issues/530)).
- Task assignment and planning improved via Lab 7 workflows (#511)[https://github.com/bounswe/bounswe2025group7/issues/511].
- Team successfully adapted to new mobile Docker requirement.

## **5. Requirements Addressed in Milestone 2**
| Requirement | Status | Notes |
|------------|--------|-------|
| R1 – Track calorie intake | **Completed** | Backend + Web + Mobile ([#525](https://github.com/bounswe/bounswe2025group7/issues/525), [#518](https://github.com/bounswe/bounswe2025group7/issues/518), [#488](https://github.com/bounswe/bounswe2025group7/issues/488), [#534](https://github.com/bounswe/bounswe2025group7/issues/534)) |
| R2 – Search & view recipes | **Completed** | Backend ([#531](https://github.com/bounswe/bounswe2025group7/issues/531), [#532](https://github.com/bounswe/bounswe2025group7/issues/532)), mobile search ([#548](https://github.com/bounswe/bounswe2025group7/issues/548)/[#537](https://github.com/bounswe/bounswe2025group7/issues/537)) |
| R3 – View micronutrients | **Completed** | Web ([#486](https://github.com/bounswe/bounswe2025group7/issues/486), [#500](https://github.com/bounswe/bounswe2025group7/issues/500)) |
| R4 – Multi-language support | **Completed** | Web ([#529](https://github.com/bounswe/bounswe2025group7/issues/529), [#539](https://github.com/bounswe/bounswe2025group7/issues/539)), Mobile ([#530](https://github.com/bounswe/bounswe2025group7/issues/530), [#542](https://github.com/bounswe/bounswe2025group7/issues/542)) |
| R5 – JSON-LD ActivityStreams | **In Progress** | Backend utilities updated |
| R6 – Accessibility improvements | **In Progress** | Color-blind mode, dyslexic font, dark mode |
| R7 – Deployment | **In Progress** | Dockerization + GCP redeploy |
| R8 – Unit testing | **In Progress** | Tests added ([#514](https://github.com/bounswe/bounswe2025group7/issues/514), [#513](https://github.com/bounswe/bounswe2025group7/issues/513), [#499](https://github.com/bounswe/bounswe2025group7/issues/499), [#491](https://github.com/bounswe/bounswe2025group7/issues/491), [#490](https://github.com/bounswe/bounswe2025group7/issues/490), [#517](https://github.com/bounswe/bounswe2025group7/issues/517)) |

## **6. Planning & Team Process**
### **Changes Since M1**
- Adopted test-first PR workflow
- Resolved dev→main merge conflicts ([#527](https://github.com/bounswe/bounswe2025group7/issues/527), [#522](https://github.com/bounswe/bounswe2025group7/issues/522), [#526](https://github.com/bounswe/bounswe2025group7/issues/526))
- Created unified translation workflows
- Structured demo preparation added ([#510](https://github.com/bounswe/bounswe2025group7/issues/510), [#511](https://github.com/bounswe/bounswe2025group7/issues/511))

### **Plan for Completion**
- Expand E2E tests
- Fully integrate ActivityStreams
- Finalize mobile Docker environment
- Strengthen deployment on GCP
- Complete all documentation

### **GitHub Projects Board**
<img width="1703" height="885" alt="image" src="https://github.com/user-attachments/assets/64919982-6737-47e2-ad62-e3b1dd5a78c1" />

## **7. Utilized Standards**
### **7.1 ActivityStreams 2.0**
Used for modeling recipe interactions (likes, comments, saves) and feed.

### **7.2 JSON-LD 1.1**
Used for structuring recipe and nutrition metadata.

### **7.3 WCAG 2.1 AA**
Implemented accessibility changes (dyslexic font, color-blind modes, dark mode).

### **7.4 i18n Internationalization**
EN–TR–JP support across web and mobile.

## **8. UX Design: Accessibility, Inclusivity & Ethics**
### **8.1 Key Use Case**
User browses feed, interacts with recipes, logs meals in the calorie tracker, and switches languages.

### **8.2 Accessibility**
- Dyslexic-friendly text  
- Color-blind safe palette  
- Dark mode  
- Fully translated UI  

### **8.3 Inclusivity**
- Multi-language support  
- Currency conversion 
- Diverse recipe dataset  

### **8.4 Ethical Considerations**
| Risk | Mitigation |
|------|------------|
| Privacy risks | Minimal data storage, secure backend |
| Dietary bias | Diverse recipes |
| Misinformation | Schema-validated nutrition & micronutrient data |
| Dark patterns | Transparent UI, no gamification |

## **9. Testing**
### **9.1 Unit Tests**
Backend: LikeService, CommentService, SavedRecipeService, InterestForm, Unlike endpoint  
Mobile: Calorie tests, mobile test suite  
Web: Translation tests

### **9.2 Integration Tests**
Calorie tracking flows and recipe retrieval

### **9.3 End-to-End Tests**
Feed → Recipe → Save → Calorie log

### **9.4 UI/UX Tests**
Manual accessibility checks  
Responsive design tests

## **10. The Software (0.2.0-beta Pre-release)**
### **10.1 Release**
**Name:** `0.2.0-beta`  
**Tag:** `customer-milestone-2_cmpe451-fall2025`  
**Features:** Calorie tracking, micronutrients, EN/TR/JP, ActivityStreams, semantic improvements.

### **10.2 Deployment**
#### Web:
- `docker-compose.yml`
- `.env.example` -- will be filled

#### Mobile:
- Dockerfile  
- `.env.example` -- will be filled

### **10.3 Clean Environment Requirement**
Deployment instructions must run in a clean environment (VM or fresh machine).

---
