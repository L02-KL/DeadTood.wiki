# Goal

The Minimum Viable Product (MVP) version of **DeadTood** aims to solve the core academic pain points faced by students - especially those at **Ho Chi Minh City University of Technology (HCMUT)** - by helping them track deadlines, manage study tasks, and receive timely reminders.

The purpose of the MVP is to validate whether students truly find value in an app that organizes their academic workload, before investing in advanced features like AI suggestions or social collaboration.

# MVP Feature List

| # | Feature | Description | Impact | Effort | Justification |
|---|----------|--------------|---------|---------|----------------|
| 1 | Task & Deadline Tracking | Create tasks (assignments, quizzes, or projects) and link them to specific courses with due dates. | Very High | High | The most essential function - keeps students on top of their academic workload. |
| 2 | Dashboard Overview | Displays all upcoming tasks sorted by urgency (color-coded: red = urgent, yellow = soon, green = done). | High | Medium | Gives students a quick, visual summary of their study status each week. |
| 3 | Basic Authentication (Google / Email) | Simple sign-in for identifying users and syncing data. | Medium | Medium | Supports data security and future integration with cloud databases. |
| 4 | Smart Reminders | Push or in-app notifications before deadlines; optional email reminders. | High | High | Directly prevents missed tasks - main factor improving user satisfaction. |
| 5 | Course Management | Add, edit, and delete courses with subject codes (e.g., CE2027, MA1011). | High | Medium | Core structure of the app; helps students organize their term logically by subject. |

## Prototype Overview

<div align="center">
  <img src="https://github.com/user-attachments/assets/d5bd9d89-4edb-4723-b898-660a7d43ffb1" width="400px"/>
  <p><em>Figure 1. Main interface for managing courses and tasks — the foundation of DeadTood’s productivity system.</em></p>
</div>

<div align="center">
  <img src="https://github.com/user-attachments/assets/19baff67-0093-4786-a800-29c4161aa116" width="400px"/>
  <p><em>Figure 2. AI Study Planner — users can paste their syllabus, and the AI automatically breaks it into smaller study modules with time suggestions.</em></p>
</div>

<div align="center">
  <img src="https://github.com/user-attachments/assets/cb7abcdf-fb8d-467a-9345-db061fe228a6" width="400px"/>
  <p><em>Figure 3. Pomodoro-style Focus Mode — helps students maintain concentration during study sessions with a visual timer and progress tracking.</em></p>
</div>

<div align="center">
  <img src="https://github.com/user-attachments/assets/4dc7795e-6c18-435d-a621-c04bad871493" width="400px"/>
  <p><em>Figure 4. Dashboard for daily habits and task progress — provides an overview of personal productivity and consistency over time.</em></p>
</div>

# Impact–Effort Matrix

| Priority Quadrant | Included Features | Explanation |
|--------------------|------------------|--------------|
| High Impact / Low Effort | Course Management, Dashboard Overview | Quick to implement, immediately valuable for testing the app’s usefulness. |
| High Impact / High Effort | Task Tracking, Smart Reminders | Define the product’s core value; worth the extra effort for MVP release. |
| Medium Impact / Low Effort | Authentication, Local Storage | Supporting features to maintain data stability and user identity. |
| Low Impact / High Effort | (Excluded for MVP) AI Suggestions, Study Insights, Group Collaboration | Planned for future releases; not essential to test product–market fit. |

# Why These Features Matter

- Focused on the core problem: Disorganized study schedules and missed deadlines among students.  
- Simple to implement: Can be built using Flutter/React Native + Firebase within 2-4 weeks.  
- Immediately testable: Provides direct user feedback on usability and feature relevance.  
- Foundation for scaling: Later versions can integrate AI study planning, Pomodoro timer, and group study modules easily.  

# Example MVP User Flow

1. Sign in with Google or Email.  
2. Add courses for the current semester (e.g., 251, 252).  
3. Create tasks linked to these courses (e.g., “Assignment 1”, “Lab Report”).  
4. View dashboard to see upcoming deadlines.  
5. Receive reminders 1-2 days before each deadline.  

This simple workflow demonstrates the value of the app and provides data on how students interact with the system.

# Post-MVP (Next Iteration Features)

Once the MVP is validated through user feedback, future updates may include the following advanced features:

| Category | Planned Feature | Benefit |
|-----------|-----------------|----------|
| AI Integration | AI-powered Study Planner: Users can input their course syllabus or learning objectives, and the AI automatically breaks down the content into smaller learning modules with suggested study hours. <br> Smart Email Plugin: Syncs directly with Gmail or Outlook to detect upcoming deadlines from emails and create tasks automatically in DeadTood. | Personalized study planning and seamless integration with students’ academic workflows. |
| Productivity Tools | Pomodoro timer and habit tracker integration. | Encourages consistent study behavior and focus. |
| Collaboration | Group study rooms or class-based sharing. | Builds peer accountability and motivation among classmates. |
| Enhanced Analytics | Weekly performance and workload reports. | Helps students evaluate study efficiency and workload balance. |

# Summary

The MVP version of **DeadTood** focuses on helping students manage academic deadlines efficiently with just the essential features.  
These features are high impact, low complexity, and form the foundation for a scalable, data-driven study assistant.

“Start small, solve a real pain point, and grow from genuine user feedback.” - DeadTood Team
