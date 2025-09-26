# Team-Management
# 📘 White Paper: Team Task and Project Planning WebApp

## 🧭 Introduction

This document outlines the requirements, features, and technical architecture for a web-based team task and project planning tool. The application is intended to be mobile-friendly, user-centric, and scalable for internal team use, with an emphasis on effort tracking, availability planning, and process transparency.

---

## ⚙️ High-Level Overview

- **Tech Stack**:
  - Frontend: React.js
  - UI Framework: MUI (Material UI) for responsive and accessible UI
  - State Management: Local state (`useState`, `useReducer` or Zustand)
  - Charts: Recharts or Chart.js
  - Calendar: FullCalendar or MUI Calendar
  - Hosting: GitHub Pages / Vercel / Netlify
- **Initial Scope**: Local state only, no backend or authentication
- **Portability**: Codebase hosted on GitHub for future deployment into any org

---

## 📄 Application Pages & Features

### 1. 📒 Order Book

The Order Book is the central registry for all projects being tracked by the team.

#### Features:
- List of all projects
  - Status: Wishlist | Pending Confirmation | Confirmed
  - Name, Owner, Timeline, Category (CTB/RTB/Other)
- **Template Project Entry**:
  - Select from predefined project templates
  - Auto-generates task list with pre-filled timelines & effort estimates
  - Timeline alignment based on selected project start date
- **New Project Entry**:
  - Manual entry of project details and custom task creation
- On marking a project as **"Confirmed"**:
  - Tasks are automatically added to the Task List
- Support for **adding more project fields in future** (extensible)

---

### 2. 👥 Team Members & Availability

Manage team member data, availability, and planned time off.

#### Features:
- Add/edit/remove team members
  - Name, ID, Weekly Availability (in hours)
- Manage vacation calendar
  - Calendar input for selecting vacation days
  - Automatically adjusts effective availability
- Summary view of:
  - Weekly hours available per member
  - Time off conflicts (optional for future)

---

### 3. 📋 Task List

Centralized list of all tasks (CTB, RTB, and others) with detailed info.

#### Features:
- Task ID Format: `{Category}-{YYYY}-{MM}-{Sequence}`  
  - Example: `CTB-2025-09-0001`
- Subtask ID Format: `{MainTaskID}-{SubtaskNumber}`  
  - Example: `CTB-2025-09-0001-1`
- Fields per task:
  - Title, Category (CTB/RTB/Other)
  - Assigned To
  - Estimated Effort (in hours)
  - Start Date (calendar input)
  - End Date (default to end of year)
  - Status: To Do / In Progress / Done
  - Recurrence: None | Daily | Weekly | Monthly
- On "Close Task":
  - Prompt for **Lessons Learnt** (optional but encouraged)
- Subtask support (UI for collapsing/expanding)
- Task filters:
  - By category, assignee, date, recurrence

---

### 4. 📆 Weekly Focus

Helps team plan the upcoming week by selecting focus tasks.

#### Features:
- Auto-generated task list for the current/next week per team member
- Team member can "tick" tasks they plan to focus on
- Used later for comparison in reporting (planned vs actual work)
- Optional notes per week

---

### 5. 📊 Reports & Charts

Visual dashboards to help teams monitor capacity and progress.

#### Charts:
- Capacity vs Effort (by team member, per week)
- CTB vs RTB effort allocation
- Task status breakdown (To Do / In Progress / Done)
- Burn-down or progress over time
- Weekly focus vs completed tasks

---

### 6. 🧠 Lessons Learnt

Knowledge base capturing learnings from tasks, projects, or incidents.

#### Features:
- Add manually or on task close
- Tag lessons:
  - "Root Cause", "Success", "Improvement Suggestion", etc.
- Searchable and filterable by:
  - Project
  - Team member
  - Category or tag

---

### 7. 🛠️ Vendor Issues Tracker

Log and track vendor-related issues that affect task/project execution.

#### Features:
- Fields:
  - Date of Incident
  - Impacted Service
  - Description
  - Resolution
  - Status: Open / Resolved / Escalated
  - Severity: Low / Medium / High
- Filter by vendor, status, date range

---

📅 Feature Roadmap
✅ MVP Scope

Order Book with templates
Team & Task management
Weekly focus
Local storage state
Charts for basic reporting

🚀 Post-MVP Ideas

Backend integration (Firebase/Supabase)
Login & authentication
Export to CSV/Excel/PDF
Notifications/reminders
Project tagging, priority levels

🎨 UI/UX Design Considerations

Use MUI for polished, responsive, mobile-friendly UI
Dark/light mode (optional for v1)
Use side drawer or top nav for main pages
Accessibility (keyboard navigation, labels)

📌 Assumptions & Constraints

One team context per app (no org-switching)
No backend or multi-user sync yet
No authentication/login in MVP
Future fields in Order Book will be handled via schema updates

📚 Appendix
Template Project Examples:

New Joiner Onboarding:
Predefined tasks like account setup, access request, intro meetings
Monthly Release Cycle:
Fixed list of recurring tasks with due dates

## 🧱 Data Models (Simplified JSON Examples)

### TeamMember
```json
{
  "id": "user123",
  "name": "Alice",
  "weeklyAvailability": 40,
  "vacationDays": ["2025-10-01", "2025-10-02"]
}

### Task

{
  "id": "CTB-2025-09-0001",
  "category": "CTB",
  "title": "Redesign login page",
  "assignedTo": "user123",
  "estimatedEffort": 16,
  "startDate": "2025-09-25",
  "endDate": "2025-12-31",
  "status": "In Progress",
  "recurrence": "weekly",
  "lessonsLearnt": "",
  "subtasks": [
    {
      "id": "CTB-2025-09-0001-1",
      "title": "Design wireframe",
      "status": "Done"
    }
  ]
}

### Project (Order Book Entry)

{
  "id": "proj-001",
  "name": "Mobile App Redesign",
  "category": "CTB",
  "status": "Confirmed",
  "templateUsed": true,
  "startDate": "2025-10-01",
  "endDate": "2025-12-31",
  "tasks": ["CTB-2025-10-0001", "CTB-2025-10-0002"]
}


