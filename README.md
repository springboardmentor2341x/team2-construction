# 🏗️ BuildTrack – Construction Management System

BuildTrack is a web-based Construction Management System designed to simplify the management and monitoring of construction projects. It provides a centralized platform for managing projects, tracking budgets and expenses, and maintaining project reports and documentation.

## 📌 Project Overview

Construction projects involve multiple activities, financial records, and documentation. BuildTrack provides an organized interface to manage these operations efficiently in one place.

The application currently includes three main modules:

- Project Management
- Budget and Cost Management
- Reports and Documentation

Users can add, view, search, and delete records through an interactive user interface.

## ✨ Features

### 1. Project Management

- View all construction projects.
- Add new projects.
- Search for projects.
- View detailed project information through dialog boxes.
- Delete projects with confirmation.
- Display project manager details.
- View project start and end dates.
- Track project status.

### 2. Budget and Cost Management

- View total budget.
- View total expenses.
- View remaining budget.
- Add new project budgets.
- Search for projects.
- View detailed budget information through dialog boxes.
- Delete budget records with confirmation.
- Automatically calculate remaining budget.
- Calculate budget utilization percentage.
- Display budget status: On Track, High Usage, and Over Budget.

### 3. Reports and Documentation

- View available reports.
- Search reports.
- View complete report details through dialog boxes.
- Delete reports with confirmation.
- Display report name.
- Display associated project.
- Display report type.
- Display report date.
- Track report status.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Angular | Frontend framework |
| TypeScript | Application logic |
| HTML | Page structure |
| CSS | Styling and layout |
| Angular Routing | Navigation between modules |
| Angular Forms | Form handling |
| Git & GitHub | Version control and collaboration |

## 📂 Project Structure

```text
frontend/
│
├── src/
│   ├── app/
│   │   ├── budget/
│   │   │   ├── budget.ts
│   │   │   ├── budget.html
│   │   │   └── budget.css
│   │   │
│   │   ├── projects/
│   │   │   ├── projects.ts
│   │   │   ├── projects.html
│   │   │   └── projects.css
│   │   │
│   │   ├── reports/
│   │   │   ├── reports.ts
│   │   │   ├── reports.html
│   │   │   └── reports.css
│   │   │
│   │   ├── app.ts
│   │   ├── app.html
│   │   ├── app.css
│   │   ├── app.routes.ts
│   │   └── app.config.ts
│   │
│   ├── main.ts
│   └── styles.css
│
├── package.json
├── angular.json
├── tsconfig.json
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm
- Angular CLI

### Installation

1. Clone the repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Navigate to the frontend directory:

   ```bash
   cd frontend
   ```

3. Install the required dependencies:

   ```bash
   npm install
   ```

4. Start the Angular development server:

   ```bash
   ng serve
   ```

5. Open your browser and visit:

   ```text
   http://localhost:4200/
   ```

## 🎯 Project Objective

BuildTrack aims to make construction project management more organized by bringing project information, financial tracking, and documentation together in a single application.

## 📝 Conclusion

BuildTrack provides a centralized solution for managing construction projects, monitoring budgets and expenses, and organizing project reports. By bringing these essential activities together in one application, it helps make construction project management more structured, accessible, and efficient.

---

**BuildTrack – Simplifying Construction Project Management.**
