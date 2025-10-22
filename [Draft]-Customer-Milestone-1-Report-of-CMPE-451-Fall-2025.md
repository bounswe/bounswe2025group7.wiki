# 🧩 Milestone Report — Customer Milestone 1
**Project:** HeatH – Affordable and Healthy Eating Hub  
**Team:** bounswe2025group7  
**Date:** 22 October 2025  
**Repository:** [https://github.com/bounswe/bounswe2025group7](https://github.com/bounswe/bounswe2025group7)

---

## 1. Summary of Project Status and Planned Changes

At this stage, the team successfully completed **Milestone 1: Mobile App Development, Semantic Search & FatSecret API Integration**.  
The **mobile application** has reached feature parity with the web version, providing consistent functionality across platforms.  
The **backend** now supports **semantic search** for recipes and integrates with the **FatSecret API** to fetch nutrition data such as calories and macronutrients. 
The project was **DigitalOcean** from the ground up.


### Planned Changes
- Implement **meal planning** and **calorie tracking** features to support personalized healthy-eating goals.  
- Add **recipe healthiness badges** (e.g., “High Protein”, “Low Carb”) and **allergen indicators** (e.g., “Lactose-Free”, “Nut-Free”).  
- Extend the **language support** system in number and in quality to enhance inclusivity and localization.
- Add **ingredient measurement units** to provide a better idea about the recipes hosted on the app.

---

## 2. Summary of Customer Feedback and Reflections

During the milestone review, our instructor provided the following feedback:

- The **FatSecret API integration** and **semantic search** were well executed and aligned with the project’s vision.  
- The instructor encouraged extending the project toward **calorie tracking** and **meal planning**, since these features would increase the platform’s practical value.  
- It was suggested to explore **badges for recipe healthiness** and **possible allergen indicators** to guide users with dietary restrictions.  
- The **language switch functionality** was highlighted as a positive and inclusive design choice; however, it was pointed out that it **could benefit from extensions** for dynamic recipe labels or local nutritional data.

### Reflections
The team realized the importance of designing for diverse dietary needs and plans to incorporate these suggestions in upcoming milestones.  
We also learned that maintaining localization across both web and mobile interfaces requires better string management and will refactor our translation module accordingly.

---

## 3. List and Status of All Project Deliverables

| Deliverable | Description | Status |
|--------------|-------------|--------|
| **Mobile App Root Project** | React Native base with navigation and core screens | ✅ Completed |
| **Semantic Search Backend** | Recipe search with semantic filtering | ✅ Completed |
| **FatSecret API Integration** | Nutrition and calorie data retrieval | ✅ Completed |
| **Nutrition Data Display** | Calories and macros shown in recipe details | ✅ Completed |
| **Language Switch Service** | Global multilingual support for UI | ✅ Completed |
| **Login & Authentication Pages** | JWT-based auth for web/mobile | ✅ Completed |
| **Accessibility Features** | Dark mode, dyslexic font, color-blind options | ✅ Completed |
| **DigitalOcean Deployment** | Updated environment with new backend | ✅ Completed |
| **Mobile RecipeDetail Screen** | Displays full recipe info with nutrition data | ✅ Completed |
| **Unit Tests (Mobile)** | Implemented base test coverage | ✅ Completed |

---

## 4. Evaluation of Deliverables and Impact on Project Plan

All goals defined for this milestone were achieved successfully.  
This progress provides a solid foundation for **Milestone 2**, where we will focus on implementing **meal planning**, **calorie tracking**, and **recipe classification** features.  
The team will also extend the use of language support and accessibility features to all new modules.  

The timely delivery of this milestone allows the overall project plan to continue **on schedule** without adjustments.

---

## 5. Evaluation of Tools and Processes

| Tool / Process | Purpose | Evaluation |
|----------------|----------|-------------|
| **GitHub Projects (Kanban)** | Sprint & issue tracking | Very effective for team coordination |
| **Pull Requests & Code Reviews** | Code quality control | Used consistently with detailed discussions |
| **GitHub Actions CI/CD** | Automated testing and build checks | Stable; ensures clean merges |
| **DigitalOcean Deployment** | Cloud hosting for backend | Reliable and easy to maintain |
| **Figma + Mockups** | UI/UX consistency | Helped maintain visual alignment between web and mobile |
| **Agile Scrum (2-week sprints)** | Iterative development | Kept deliverables manageable and reviewable |

---

## 6. Requirements Addressed in This Milestone

| Category | Requirement | Status |
|-----------|--------------|--------|
| **Functional** | User authentication (login/signup) | ✅ Done |
|  | Recipe search and semantic filtering | ✅ Done |
|  | Nutrition data integration (FatSecret API) | ✅ Done |
|  | Mobile recipe view and navigation | ✅ Done |
| **Non-Functional** | Accessibility features (dark mode, dyslexic font) | ✅ Done |
|  | Deployment to DigitalOcean | ✅ Done |
|  | Multilingual support | ✅ Done |

---

## 7. Individual Contributions

### **1. Burak Korkmaz**
- **Responsibilities:** Backend development, API integration, deployment.  
- **Main Contributions:** Developed FatSecret API adapter; led DigitalOcean deployment; maintained backend testing.  
- **Key PRs:** [#344](https://github.com/bounswe/bounswe2025group7/pull/344), [#436](https://github.com/bounswe/bounswe2025group7/pull/436), [#454](https://github.com/bounswe/bounswe2025group7/pull/454)  
- **Non-Code:** Managed documentation for API and deployment setup.

---

### **2. Kerem Bozkurt**
- **Responsibilities:** Frontend (Web/Mobile shared logic).  
- **Main Contributions:** Developed language switch service, integrated recipe detail navigation, ensured theme consistency.  
- **Key PRs:** [#331](https://github.com/bounswe/bounswe2025group7/pull/331), [#444](https://github.com/bounswe/bounswe2025group7/pull/444)  
- **Non-Code:** Contributed to accessibility documentation and translation testing.

---

### **3. Kerem Kurt**
- **Responsibilities:** UI/UX development for mobile and web.  
- **Main Contributions:** Implemented navigation bar, feed pagination, and comment functionality.  
- **Key PRs:** [#395](https://github.com/bounswe/bounswe2025group7/pull/395), [#452](https://github.com/bounswe/bounswe2025group7/pull/452)  
- **Non-Code:** Performed UI testing and coordinated Figma updates.

---

### **4. Hasan Arda Güneş**
- **Responsibilities:** Backend semantic search and optimization.  
- **Main Contributions:** Built semantic search logic; integrated nutrition data flow between backend and frontend.  
- **Key PRs:** [#345](https://github.com/bounswe/bounswe2025group7/pull/345), [#447](https://github.com/bounswe/bounswe2025group7/pull/447)  
- **Non-Code:** Documented backend endpoints and planned performance enhancements.

---

### **5. Duran Kaan Altın**
- **Responsibilities:** Mobile frontend development, documentation.  
- **Main Contributions:** Implemented `RecipeDetail` and `MyRecipe` screens; handled navigation refactors and minor bug fixes.  
- **Key PRs:** [#435](https://github.com/bounswe/bounswe2025group7/pull/435), [#450](https://github.com/bounswe/bounswe2025group7/pull/450), [#461](https://github.com/bounswe/bounswe2025group7/pull/461)  
- **Non-Code:** Authored milestone report sections and maintained release notes.

---

### **6. Yiğit Kağan Poyrazoğlu**
- **Responsibilities:** Mobile frontend developer, authentication & branding.  
- **Main Contributions:** Built login/auth pages on mobile. 
- **Key PRs:** [#434](https://github.com/bounswe/bounswe2025group7/pull/434), [#441](https://github.com/bounswe/bounswe2025group7/pull/441)  
- **Non-Code:** Created visual assets and contributed to UI branding. Organized Github project to reflect the potential roadmap for the coming milestones.

---

### **7. Yiğit Memceroktay**
- **Responsibilities:** Testing & QA.  
- **Main Contributions:** Developed unit test suite for mobile and API modules.  
- **Key PR:** [#448](https://github.com/bounswe/bounswe2025group7/pull/448)  
- **Non-Code:** Maintained test coverage metrics and CI integration.

---

### **8. Erencem Özbey**
- **Responsibilities:** Accessibility & user experience.  
- **Main Contributions:** Implemented dark mode, dyslexic font, and color-blind accessibility support.  
- **Key PR:** [#459](https://github.com/bounswe/bounswe2025group7/pull/459)  
- **Non-Code:** Conducted accessibility review and drafted future improvement plan.

---

## 8. Reflection & Next Steps

**Milestone 1** was fully successful and established a strong technical base for the upcoming iterations.

### Next Focus Areas
- **Meal planning module** with daily calorie recommendations.  
- **Calorie tracking dashboard** linked to FatSecret data.  
- **Recipe badges** (e.g., “High Fiber”, “Gluten-Free”) and **allergen flags** for user safety.  
- **Extended localization** for recipe and nutrition labels.

The project is progressing according to schedule and aligns with the feedback and expectations provided by our instructor.

---

✅ *Milestone 1 successfully delivered. The HeatH project continues to meet its goals for accessibility, usability, and healthy-lifestyle support.*