# Design

## Overview

The system was designed using an iterative, user-centred approach.  
Initial wireframes were created based on the personas and user stories, followed by UX testing and refinement.

The goal of the design process was to ensure that the interface is clear, simple, and aligned with user needs while remaining feasible to implement within the project timeframe.

## Methodology

UX was designed and implemented via the following process:
- UX Specifications and features were derived from Persona's and User Stories
- A V1 Wireframe, unannotated wireframe is hand drawn by Aram
- UX testing is done on the V1 Wireframe, with a participant simulating usage as if it was an app by "completing" tasks. 
- Observations and Improvements are used to create V2 hand-drawn wireframe.
- UX testing is done again on the V2 wireframes on a different participant, with only previous failed tests being retested.
- The V2 wireframe is developed into a polished, digital Wireframe that is sent to Yiming for backend development and a basic HTML frontend template
- Frontend is refined and finalized for mobile and desktop view by Aram.

A mobile-first approach was decided as mobile-first applications tend to be more accessible across both platforms than the other way around. Hand-drawn wireframes are done in mobile view only while the final digital wireframe is adapted to desktop view.  


Hand-drawn wirerfames were used during the early design stages because they allowed for rapid iteration and modification before implementation. Annotations were excluded to support an authentic simulation of UX testing process by participants. This made it easier to iterate quickly and efficiently before the final digital wireframe is created.

---

## Dashboard Design

### Initial Wireframe (v1)

### Daily View

<img width="458" height="744" alt="dashboard v1" src="https://github.com/user-attachments/assets/4107338b-ffb4-4cc0-aadf-b2768a5be7f1" />

### Weekly View

<img width="368" height="580" alt="Weekly v1" src="https://github.com/user-attachments/assets/38562dfb-cbd8-40ee-8527-bbc0bcdac5ad" />

The initial dashboard was designed to display:

- Daily calorie and macro summary  
- List of meals consumed  
- Feedback on intake  
- Navigation to logging and other features  

This layout was primarily influenced by Johnny (tracking) and Michelle (understanding intake), while also considering Reginald’s need for simplicity.

---

### UX Testing (Test 1)

A usability test was conducted on the initial wireframe.

**Participant:**  
A student familiar with mobile applications but unfamiliar with the system.

**Tasks:**
- Identify total calorie intake  
- Interpret macro breakdown  
- Find how to log a meal  

**Observations:**
- The participant could find total calories but hesitated when interpreting macro information  
- The feedback section was not immediately visible  
- The “Add Meal” action was not obvious  
- The layout felt slightly cluttered  

---

### Improvements (v2)

Based on the UX testing results, the following changes were made:

- Feedback section moved higher for visibility  
- Macro summary simplified and spaced more clearly  
- Layout divided into clearer sections (summary, feedback, meals)  
- Navigation made more obvious  

---
### Second Wireframes (Dashboard V2)

## Daily View

<img width="3024" height="4032" alt="dashboard v2" src="https://github.com/user-attachments/assets/619ab26a-e176-48fe-a5c9-d7c03ea204bc" />

- Note: Weekly View was not updated as the only refinement was to do with colour, and the drawn wireframes are monochromatic. This was instead explained to the participant so they were aware its meant to be color coded)

### UX Testing (Test 2 – Refinement)

A second round of testing focused on previously identified issues with a different participant, a high school student in his final year.

**Tasks:**
- Identify macro summary  
- Locate feedback  
- Find how to log a meal  

**Observations:**
- Macro information was understood more quickly  
- Feedback section was immediately visible  
- The participant could identify how to log a meal without hesitation  

**Conclusion:**  
The key usability issues from the initial design were resolved. The interface was considered clear and usable for core tasks.

---

### Final Dashboard Wireframe (v3 – Digital)

<img width="313" height="390" alt="Week Wireframe" src="https://github.com/user-attachments/assets/3e5d6b52-608c-4ea1-8b85-f52cba1fcef4" />


This version represents the final design used for implementation.

---

## Design Decisions

Several key design decisions were made during development:

- A simple and uncluttered layout was prioritised to support usability for all personas  
- Features were kept minimal to reduce complexity and ensure reliability  
- The interface was designed conceptually for mobile use but implemented in a simplified layout for development efficiency  

---

## Scope Considerations

Additional features such as recipe browsing and allergen filtering were explored during early design stages (influenced by Sasha), but were not included in the final system.

This decision allowed the project to focus on delivering a complete and functional core system within the available timeframe.

---