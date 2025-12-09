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

### 0:00 – 0:30 — Introduction (Speaker: Duran)
- Brief project intro and narrative: *Ayşe’s healthier-eating journey.*
- Emphasis on user-focused demo and realistic data.

### 0:30 – 1:30 — Login & Dashboard (Speaker: Burak)
- Login as Ayşe  
- Show dashboard: weekly calories, notifications, trending recipes  
- Immediate demonstration due to preloaded data

### 1:30 – 2:30 — Exploring Recipes (Speaker: Kerem B.)
- Search “Chicken”  
- Open recipe page  
- Show ingredient scaling (g/ml/piece)  
- Display JSON-LD/ActivityStreams metadata  

### 2:30 – 3:30 — Adding a Meal to Log (Speaker: Eren)
- Add recipe to lunch with 1.5 portions  
- Show calorie recalculation  
- Display portion-empty validation (edge case)

### 3:30 – 4:00 — Recommendations (Speaker: Arda)
- Navigate to recommendations  
- Show personalized results based on weekly patterns

### 4:00 – 5:00 — Viewing Weekly Trends (Speaker: Melike)
- Open analytics page  
- Show trends, calorie spikes, and insights  
- Highlight smooth visualization

### 5:00 – 5:45 — Edge Case Scenario (Speaker: Yiğit M.)
- Attempt adding a recipe with missing required fields  
- Show validation and error messages  
- Demonstrate resilience to incomplete data

### 5:45 – 6:15 — JSON-LD / ActivityStreams Compliance (Speaker: Hasan)
- Display example activity (Create, Like)  
- Show expanded vs compact JSON-LD forms  
- Mention compliance with W3C rules

### 6:15 – 7:00 — Cross-Platform Demonstration (Speaker: Poyraz)
- Switch to mobile  
- Login as Melike  
- Show synced logs, consistent recommendations  
- Demonstrate multi-platform consistency

### 7:00 – 7:30 — Summary & Closing (Speaker: Duran)
- Recap narrative: Ayşe’s journey supported by HeatH  
- Reinforce completeness, reliability, and demo readiness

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