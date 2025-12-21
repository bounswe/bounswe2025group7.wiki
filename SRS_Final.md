# 🧩 Software Requirements Specification (SRS) - Final Version
**Project Title:** HeatH – Affordable and Healthy Eating Hub  
**Date:** 21 December 2025  
**Team:** bounswe2025group7  
**Tech Stack:** Java Spring Boot · PostgreSQL · React / React Native  

---

## 1. Introduction

### 1.1 Purpose  
This document specifies the software requirements for *HeatH – Affordable and Healthy Eating Hub*. It has been updated for Milestone 3 to reflect the final implementation of scoring systems, dynamic measurement units, and advanced calorie analytics.

### 1.2 Scope  
HeatH supports Regular Users and Administrators. Core features now include:
- **Automated Healthiness Scoring** for recipes.
- **Community-driven Easiness Rating** system.
- **Dynamic Unit Support** (Metric & Imperial).
- **Personalized Calorie Tracking** with visual charts.

---

## 3. System Features and Requirements (Updated)

## 3.1 Functional Requirements

### 3.1.1 User Management & Localization
| ID | Requirement | Priority |
|----|--------------|----------|
| 3.1.1.1 | Users shall create, edit, and delete profiles. | High |
| 3.1.1.2 | The system shall support both English and Turkish UIs. | Medium |
| 3.1.1.3 | The system shall allow users to toggle between Metric and Imperial measurement systems globally. | High |

### 3.1.2 Recipe Management & Scoring
| ID | Requirement | Priority |
|----|--------------|----------|
| 3.1.2.1 | The system shall allow recipe creation, editing, and sharing. | High |
| 3.1.2.2 | The system shall support non-metric units (Cups, Spoons) and automatically convert them to weight for nutritional calculations. | High |
| 3.1.2.3 | The system shall automatically generate a "Healthiness Score" (0-5) based on recipe nutritional data. | High |
| 3.1.2.4 | Users shall be able to rate the "Easiness" of a recipe, and the system shall display a rolling community average. | Medium |

### 3.1.3 Meal Planning & Analytics
| ID | Requirement | Priority |
|----|--------------|----------|
| 3.1.3.1 | The system shall recommend meals based on nutrition goals. | High |
| 3.1.3.2 | The mobile application shall provide visual charts (Bar/Pie) representing daily and weekly calorie/macro intake. | High |
| 3.1.3.3 | The system shall calculate meal affordability based on user budget. | High |

### 3.1.4 Social Interaction
| ID | Requirement | Priority |
|----|--------------|----------|
| 3.1.4.1 | Users shall like, comment, and follow other users' posts using ActivityStreams JSON-LD. | Medium |
| 3.1.4.2 | All actions shall generate ActivityStream events for interoperability. | Medium |

---

## 3.2 Non-Functional Requirements

| Category | Requirement |
|-----------|-------------|
| **Usability** | Interfaces shall comply with WCAG 2.1. System shall support a high-contrast "Dark Mode" to reduce eye strain. |
| **Security** | All data shall be encrypted using TLS 1.3 in transit and AES-256 at rest. |
| **Performance** | The system shall respond to 95% of user requests within 2 seconds. |
| **Reliability** | The system shall maintain 99.5% uptime. |
| **Interoperability** | The system shall use standardized conversion ratios to ensure data consistency between Metric and Imperial units. |

---

## 4. External Interface Requirements

### 4.1 User Interface
- Color palette meets **WCAG contrast ratio ≥ 4.5:1**. 
- Interactive charts for calorie visualization.
- Dual-mode UI (Light / Dark).
- Multi-language toggle (English ↔ Turkish). 

---

## 5. Ethics, Data Protection, and Accessibility

### 5.3 Accessibility (W3C WCAG 2.1)
| Principle | Example Implementation |
|------------|-----------------------|
| Perceivable | Text alternatives for all media; **Dark Mode for visual sensitivities.** |
| Operable | Full keyboard navigation and gesture support. |
| Understandable | Consistent layout and **Unit Toggles for regional inclusivity.** |
| Robust | Compatible with assistive technologies (screen readers). |

---

## 7. Final Traceability Matrix (Milestone 3)

| User Need | Requirement ID | Implementation Reference |
|------------|----------------|---------------------------|
| Track nutrition goals | 3.1.3.2 | Mobile `/calorie-charts` module |
| Standardized Units | 3.1.1.3 / 3.1.2.2 | `MeasurementUnit` ENUM & Backend Scaling |
| Recipe Health Quality | 3.1.2.3 | `/healthiness-score` API |
| Recipe Difficulty Rating| 3.1.2.4 | `/rate-easiness` API & Repository |
| Visual Accessibility | NFR-Usability | Global Dark Mode Refactor (PR #608) |

---

## 8. Appendices
- **A. W3C JSON-LD Playground Validation:** [https://json-ld.org/playground/](https://json-ld.org/playground/)  
- **B. Accessibility Test:** [https://wave.webaim.org/](https://wave.webaim.org/)  
- **C. Ethical Review Checklist:** Included under `/docs/EthicsAndAccessibility.md`  

