# Lab 9: Milestone 3 Demo Preparation

## 1. Demo-Data Strategy (Content & Use-Case Alignment)

### 1.1 User Roles & Profiles

| Role | Example User | Purpose in Demo |
|------|--------------|-----------------|
| **Standard User** | ayse.heath@example.com | Demonstrates daily usage: browsing recipes, logging meals, receiving recommendations. |
| **Power User** | fitness.melike@example.com | Used to show analytics, long-term trends, and insights. |
| **Content Creator** | chef.levent@example.com | Demonstrates curated recipe creation with metadata. |

### 1.2 Pre-Populated Recipe Dataset

We preload:

- **12 complete recipes** with:
  - ingredient quantities in grams, ml, and pieces  
  - macro & calorie metadata  
  - W3C/JSON-LD ActivityStreams-compliant metadata  
- **3 trending recipes** with higher activity  
- **1 edge-case recipe** missing optional fields  

These support searching, filtering, validation, metadata display, and activity-stream demos.

### 1.3 Calorie & Nutrition Logs

**For Ayşe (primary persona):**
- 7 days of meal logs (breakfast/lunch/dinner)
- 2 abnormal calorie spikes → triggers insights
- 1 missing-portion entry → validation demonstration

**For Melike (power user):**
- 30-day historical dataset for trends and analytics

### 1.4 ActivityStreams-Compliant Demo Events

Pre-logged actions:

- `Create` activity for recipes  
- `Like` and `Save` activities  
- `Update` activity for edited recipe  

Allows demonstration without creating actions live.

### 1.5 Edge-Case Data

Included for robustness:

- Recipe with expired badge  
- User with no history  
- Nutrition logs with mixed units (g/ml/piece)

### 1.6 Rationale

- Ensures realistic and narrative-driven demo flow  
- Eliminates need for real-time data entry  
- Guarantees deterministic behavior across web/mobile  
- Supports validations, analytics, recommendations, and metadata demonstrations

---

## 2. Demo Plan (Presentation Flow & Key Scenarios)

### 0:00 – 1:00 — Introduction (Speaker: Kerem Bozkurt)
- Brief project intro and what is done in this milestone.
- Emphasis on user-focused demo and realistic data.

### 1:15 – 3:00 — Cup Size Demonstration (Speaker: Kerem Haktan Kurt)
- Kerem Haktan Kurt creates a recipe by using ingredients.
- He chooses different cup size for different ingredients.
- He will select gram and tablespoon sizes for 2 different ingredient.

### 3:15 – 4:00 — Checking Healthiness score (Speaker: Hasan Arda Güneş)
- Hasan Arda Güneş will want to see the healthiness score of the Banana Bread.
- He will see the healthiness score and make a comment.

### 4:15 – 6:00 — Cooking the Bread and Rate Easiness Score(Speaker: Hasan Arda Güneş)
- Arda will start to cook the Banana Bread. (He is not going to cook a bread in real life)
- He will finish the cooking.
- He will rate the easiness score of the recipe.

### 6:15 – End of the Presentation — End of the Presentation(Speaker: Kerem Bozkurt)
- Our team will accept the questions.
---
## 3. Demo Readiness Checklist

| Item | Status |
|------|--------|
| Database fully populated | ✔ |
| UI flow deterministic | ✔ |
| JSON-LD & ActivityStreams samples prepared | ✔ |
| Edge-case coverage included | ✔ |
| Cross-platform flow validated | ✔ |
| Speaker roles assigned | ✔ |
| Timing rehearsed | ✔ |