# User Stories and Acceptance Criteria

## Overview

User stories were derived from the job stories and define the specific functionality the system must provide.  
Each user story is accompanied by acceptance criteria, which describe how the system should behave and allow features to be tested.

---

## 1. Automatic Macro Calculation (Johnny)

**User Story:**  
As Johnny, I want macros and calories to be calculated automatically, so that I do not need to calculate them manually.

**Acceptance Criteria:**

- Given I am on the logging screen, when I enter a food item and portion, the system calculates calories and macronutrients automatically  
- The system adds the values to the daily total  

---

## 2. Custom Meal Logging (Johnny)

**User Story:**  
As Johnny, I want to log meals quickly, so that tracking my diet does not interrupt my routine.

**Acceptance Criteria:**

- Given I want to log a meal, when I enter the required details and submit, the system stores the meal  
- The meal appears in the daily list of foods  

---

## 3. Target Setting (Johnny)

**User Story:**  
As Johnny, I want to set and modify daily targets, so that I can track my progress against them.

**Acceptance Criteria:**

- Given I access the targets section, when I input or update a target, the system stores it  
- The target is displayed on the dashboard  
- The system compares current intake against the target  

---

## 4. Daily Summary (Johnny & Michelle)

**User Story:**  
As Johnny or Michelle, I want to see a daily summary of my meals and macros, so that I understand my intake.

**Acceptance Criteria:**

- Given I open the dashboard, I can see a list of meals logged today  
- The system displays total calories (and macros if available)  
- The system shows whether I am under, meeting, or exceeding my target  

---

## 5. Low Friction Logging (Michelle)

**User Story:**  
As Michelle, I want logging food to be quick and simple, so that I do not spend too much time using the app.

**Acceptance Criteria:**

- Given I open the logging feature, I can log a meal in a small number of steps  
- The process requires only essential inputs  

---

## 6. Feedback on Intake (Michelle)

**User Story:**  
As Michelle, I want to receive feedback on my daily intake, so that I can improve my diet.

**Acceptance Criteria:**

- Given I have logged meals, the system provides simple feedback  
- Feedback clearly indicates whether intake is too high or too low with customized meal suggestions depending on the situation.   

---

## 7. Accessible Interface (Reginald)

**User Story:**  
As Reginald, I want the system to be easy to read and understand, so that I can use it comfortably.

**Acceptance Criteria:**

- Given I use the system, text and layout are clear and readable  
- The interface is uncluttered and easy to navigate  

---

## 8. Simple Navigation (Reginald)

**User Story:**  
As Reginald, I want to navigate the system easily, so that I can access features without confusion.

**Acceptance Criteria:**

- Given I use the system, I can move between pages using clear navigation  
- The layout is consistent across screens  

---

## Note on Excluded Features

User stories related to recipe browsing and allergen filtering (linked to Sasha) were considered during the design phase but were not included in the final implementation. This allowed the project to prioritise core functionality and ensure a complete, working system within the available timeframe.

Full prioritisation and implementation status can be seen below:

---

## Feature Prioritisation and Implementation:
| User Story | Priority | Reason for Priority | Final Status |
|---|---|---|---|
| Automatic Macro Calculation | High | Core functionality of the system and central to Johnny’s needs | Implemented |
| Custom Meal Logging | High | Essential for fast and consistent daily tracking | Partially Implemented (see below) |
| Target Setting | High | Required for users to compare intake against goals | Implemented |
| Daily Summary | High | Key dashboard functionality used by multiple personas | Implemented |
| Low Friction Logging | High | Important for usability and reducing friction for regular use | Implemented |
| Feedback on Intake | Medium | Valuable for behaviour improvement but secondary to core tracking | Partially Implemented (see below) |
| Accessible Interface | Medium | Important for usability and inclusivity, especially for Reginald | Implemented |
| Simple Navigation | Medium | Required for a consistent and understandable user experience | Implemented |
| Recipe Browsing | Low | Outside core MVP scope and deprioritised due to time constraints | Not Implemented |
| Allergen Filtering | Low  | Idea suggested during planning but deferred to prioritise core tracking features | Not Implemented |

Feedback was implemented but downsized to include pre-defined feedback based on if certain macronutrient targets were exceeded/being insufficiently met. Food suggestions are also less dynamic than originally intended, with the intention of using LLM API's to suggest bespoke food solutions, and were instead switched to simple pre-defined food suggestions based on the current macronutrient situation. This was done in order to keep the project scope narrow and avoid prioritizing complex technical features in favour of ensuring the core system and project requirements were being met. 