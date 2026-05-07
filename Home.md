# Diet Tracking and Healthy Eating System

## Overview

This project is a web-based diet tracking system designed to help users monitor their daily food intake, understand their nutritional habits, and make informed decisions about their diet.

The system allows users to log meals, track calorie and macronutrient intake, set personal dietary targets, and receive feedback on their daily consumption.

The primary goal of the system is to provide a simple and accessible way for users to track and improve their eating habits.

---

## Target Users

The system is designed for a range of users with different needs:

- **Johnny (Gym-focused student)** – requires accurate tracking of calories and macronutrients for fitness goals such as bulking or cutting  
- **Michelle (Busy professional)** – needs a simple and fast way to understand her diet and receive guidance without spending much time  
- **Reginald (Senior user)** – benefits from a clear, readable, and easy-to-use interface  

A secondary persona (Sasha) was considered during early design stages to represent users with dietary restrictions, but related features were not included in the final implementation.

---

## Core Features

The implemented system focuses on core diet tracking functionality:

- Add and log meals with calorie and macronutrient information  
- View a daily summary of food intake  
- Track progress against user-defined nutritional targets  
- Receive simple feedback based on daily intake (e.g. over/under target)  

---

## Scope and Design Decisions

Due to the project timeframe and the limited size of our group, the system prioritises a complete and functional core feature set over additional complexity.

Features such as recipe browsing, allergen/ingredient filtering and communication with health professionals were explored during the design phase but were not included in the final implementation. This allowed the team to focus on delivering a stable and usable system that meets the primary objectives of the brief.

---

## System Structure

It was decided by consensus of the team that the project would be done in Python rather than Kotlin. 

The system is implemented as a web application with:

- A backend (Python FastAPI) responsible for handling data storage and processing  
- A frontend (HTML/CSS) responsible for displaying information and allowing user interaction, with both mobile and desktop view.  

The design follows a mobile-first approach conceptually, with a simplified layout used in implementation to ensure reliability and ease of development.

---

## Project Approach

The development of this system followed a user-centred design process:

1. Identification of user needs through personas  
2. Creation of job stories and user stories  
3. Wireframing and iterative design  
4. UX testing and refinement  
5. Implementation of core functionality  

This approach ensured that the final system aligns with user requirements while remaining achievable within the given constraints.

---

## Team and Division of Work

Due to unfortunate circumstances, only 2 out of the recommended 4-5 group participants have been available to work on the project. However this was mitigated by taking advantage of a clean and straightforward separation in roles:

Aram Ajib: Product Design & Documentation Lead
- Defined system scope and core features
- Developed personas, job stories and user stories
- Designed wireframes and carried out UX testing and iteration
- Structured and maintained the GitHub Wiki Documentation
- Defined feature requirements and ensured alignment with the marking criteria
- Designed the frontend layout and overall user experience
- Implemented final HTML/CSS design of frontend for both desktop and mobile view, with support from Generative AI 

Yiming Xu: Technical Implementation Lead
- Developed and designed the backend system using Python (FastAPI)
- Implemented core functionality such as meal logging and data handling
- Designed and implemented API endpoints to support core system functionality
- Created basic HTML templates based on final digital wireframes
- Responsible for testing protocols and ensuring documentation is legible to both team members. 
- Supported integration between backend and frontend components. 
- Handled database and system logic

This separation allowed both contributors to focus primarily on their strengths, ensuring that both the design/documentation aspects of the project and implementation of the project were completed effectively despite the reduced team size.

This clear separation of responsibilities also reduced the need for constant coordination, allowing progress to be made efficiently with communication focused on key integration points. It was particularly effective given differences in communication styles and time zones, ensuring that more language-intensive tasks (such as documentation and design rationale) were handled clearly, while implementation could progress independently without unnecessary delays.