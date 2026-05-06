# Design

## Overview

The system was designed using an iterative, user-centred approach.  
Initial wireframes were created based on the personas and user stories, followed by UX testing and refinement.

The goal of the design process was to ensure that the interface is clear, simple, and aligned with user needs while remaining feasible to implement within the project timeframe.

## Methodology

UX was designed and implemented via the following process:
- UX Specifications and features were derived from Persona's and User Stories
- A V1 Wireframe is hand drawn by Aram
- UX testing is done on the V1 Wireframe, with a participant simulating usage as if it was an app by "completing" tasks. 
- Observations and Improvements are used to create V2 hand-drawn wireframe.
- UX testing is done again on the V2 wireframes on a different participant, with only previous failed tests being retested.
- The V2 wireframe is developed into a polished, digital Wireframe that is sent to Yiming for backend development and a basic HTML frontend template
- Frontend is refined and finalized for mobile and desktop view by Aram.

A mobile-first approach was decided as mobile-first applications tend to be more accessible across both platforms than the other way around. Hand-drawn wireframes are done in mobile view only while the final digital wireframe is adapted to desktop view.  

---

## Dashboard Design

### Initial Wireframe (v1)

[Insert image of hand-drawn dashboard wireframe]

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

### UX Testing (Test 2 – Refinement)

A second round of testing focused on previously identified issues.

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

[Insert Paint.NET dashboard wireframe]

This version represents the final design used for implementation.

---

## Add Meal Screen

[Insert image of Add Meal wireframe]

The Add Meal screen was designed with simplicity in mind:

- Minimal required inputs (e.g. name, calories)  
- Clear submission button  
- Fast and low-friction interaction  

This directly supports:
- Johnny (frequent logging)  
- Michelle (time constraints)

---

## Target Setting Screen

[Insert image of Target screen wireframe]

This screen allows users to:

- Set or update daily calorie targets  
- View targets alongside their intake  

The design ensures:

- Clear input fields  
- Simple layout  
- Immediate understanding of purpose  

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