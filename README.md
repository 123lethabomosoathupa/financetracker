# Finance Tracker — Documentation Pack

> This documentation is based on a direct review of the actual project source files (`App.js`, `App.css`, `package.json`, etc.) rather than inferred from the repository name alone. Where the app has a clear limitation (e.g. no data persistence), that limitation is stated plainly rather than smoothed over.

---

## 1. Business Case

### Project Title
**Personal Expense Tracker (ZAR)**

### Project Owner
Khutso Lethabo Mosoathupa

### Executive Summary
The Personal Expense Tracker is a lightweight, single-page web application that helps an individual understand their monthly financial position at a glance. A user enters their monthly salary, logs expenses against a set of categories, and immediately sees their total spending and remaining disposable income. The project was built as a focused front-end exercise — a working MVP that demonstrates core React state management and interactive UI patterns rather than a full commercial platform.

It is intentionally scoped small: there is no login, no saved history between sessions, and no backend. It is best understood as the first, functioning slice of a larger personal-finance tool.

### Business Problem
People trying to manage a monthly budget without a dedicated tool typically run into:
- No quick way to see disposable income after expenses
- Manual, error-prone mental math to track spending
- No categorization of where money is actually going
- No simple, judgment-free way to log a purchase without opening a spreadsheet

### Proposed Solution
A simple web application that allows a user to:
- Enter and update their monthly salary
- Log an expense with a description, amount, and category
- Edit or delete an expense at any time
- See a live summary of salary, total expenses, and disposable income

### Business Objectives
- Remove the manual calculation involved in tracking a personal budget
- Give immediate visual feedback on spending versus income
- Provide a foundation that can be extended into a persistent, multi-user finance platform

### Target Users
**Individuals managing a personal monthly budget**, who want a fast way to log expenses and see their financial position without setting up an account or learning a complex tool.

### Business Benefits
- Instant visibility of disposable income
- No manual arithmetic required
- Expenses organized by category rather than a flat list
- Zero setup — no account creation required to try it

### Success Criteria
The project is considered successful (at its current MVP stage) if:
- A user can set a monthly salary and see it reflected in the summary
- A user can add an expense with a description, amount, and category
- A user can edit or delete an existing expense
- Disposable income is recalculated correctly, and visually flagged when negative
- The interface is usable on both desktop and mobile screen sizes

### Current Limitations (stated honestly)
- **No data persistence** — all data lives in React state for the current browser session only; refreshing the page clears everything
- **No authentication** — there is no concept of separate users or accounts
- **No backend or database** — the application is entirely client-side

### Future Enhancements
- Persistent storage (`localStorage`, then a real backend + database)
- User authentication for multi-user support
- Budget limits per category with progress tracking
- Monthly history and month-over-month comparisons
- Charts and visual spending analytics
- CSV/PDF export of expense history
- Recurring expense support (rent, subscriptions)

---

## 2. Technical Specification

### Project Overview
A **single-page, client-side React application** implementing CRUD-style interactions (add, edit, delete) for expense entries, with a derived, real-time financial summary. There is currently no server-side component.

### Architecture

```
Presentation & Logic Layer
─────────────────────────
Browser
   ↓
App.js (single React functional component)
   ↓
useState Hooks
  - salary / savedSalary
  - expenses[]
  - form fields (description, amount, category)
  - edit state (editingId, editDescription, editAmount, editCategory)
```

There is no separate service layer, repository layer, or database layer in the current version — all logic (adding, editing, deleting, and calculating totals) is handled directly inside the single `App` component using local state and derived values (`totalExpenses`, `disposableIncome`).

<details>
<summary>Planned layered architecture for the next iteration (click to expand)</summary>

```
Browser
   ↓
React Frontend (componentized: SalaryCard, ExpenseForm, ExpenseList, SummaryCards)
   ↓
REST API (Node.js / Express or Spring Boot)
   ↓
Service Layer (business logic)
   ↓
Repository Layer (data access)
   ↓
Database (PostgreSQL / MySQL / MongoDB)
```

</details>

### Functional Requirements

**Salary Management**
- Enter a monthly salary value
- Confirm/save the salary via a dedicated action
- Reflect the saved salary immediately in the summary card

**Expense Management**
- Add an expense with description, amount, and category
- Select a category from a fixed list: Food, Transport, Entertainment, Bills, Shopping, Health, Other
- Edit an existing expense's description, amount, or category inline
- Cancel an in-progress edit without saving changes
- Delete an expense

**Summary Calculation**
- Total expenses computed as the sum of all logged expense amounts
- Disposable income computed as salary minus total expenses
- Disposable income visually flagged (red) when negative

**Empty States**
- Display a friendly message when no expenses have been logged yet

### Non-Functional Requirements

| Category | Requirement |
|---|---|
| **Performance** | UI updates instantly on every state change (in-memory, no network round-trip) |
| **Reliability** | Add/edit actions are guarded against empty description or amount fields |
| **Usability** | Responsive layout; clear icon-based actions (edit, save, cancel, delete) |
| **Security** | Not currently applicable — no accounts, no sensitive data storage, no network calls |

### Technology Stack (verified from source)

| Layer | Technology |
|---|---|
| **Frontend Framework** | React 19 |
| **Language** | JavaScript (ES6+) |
| **Markup** | HTML5 (CRA template) |
| **Styling** | Custom CSS3 (`App.css`); Bootstrap 5 / `react-bootstrap` installed as a dependency |
| **Icons** | `lucide-react` |
| **Build Tooling** | Create React App (`react-scripts` 5.0.1) |
| **Package Management** | npm |
| **Testing (scaffolded, not yet implemented)** | Jest / React Testing Library |
| **Deployment** | Render (static hosting) |

> No backend framework, database, or authentication library is present in the current codebase.

### Data Model (client-side only)

**Expense**
| Field | Type | Notes |
|---|---|---|
| `id` | Number | Generated via `Date.now()` |
| `description` | String | User-entered label |
| `amount` | Number | Parsed as float from user input |
| `category` | String | One of the 7 fixed categories |

**Salary**
| Field | Type | Notes |
|---|---|---|
| `savedSalary` | Number | Held in component state; not persisted |

### Main Modules (as implemented in `App.js`)
- Salary input and save action
- Summary cards (Salary / Total Expenses / Disposable Income)
- Add-expense form (description, amount, category)
- Expense list with per-item edit/save/cancel/delete controls

### API Endpoints
**None.** The application does not currently make any network requests; all data is held in component state.

### System Workflow

```
User opens app
   ↓
Enters and saves monthly salary
   ↓
Adds an expense (description, amount, category)
   ↓
Summary recalculates automatically
   ↓
User may edit or delete any expense
   ↓
Summary recalculates on every change
   ↓
(Session ends — state is not saved)
```

---

## 3. User Guide

### Introduction
The Expense Tracker helps you see, at a glance, how much of your monthly salary is left after expenses. No account or setup is required — open the page and start entering data.

### Setting Your Salary
1. Open the app.
2. In the **Monthly Salary** card, enter your salary amount.
3. Click **Set Salary**.
4. Your salary now appears in the **Monthly Salary** summary card.

### Adding an Expense
1. In the **Add New Expense** card, enter a description (e.g. "Groceries").
2. Enter the amount.
3. Select a category from the dropdown (Food, Transport, Entertainment, Bills, Shopping, Health, Other).
4. Click **Add Expense**.
5. The expense appears at the top of the **Expenses** list, and the summary totals update immediately.

### Editing an Expense
1. In the **Expenses** list, click the **edit (pencil)** icon next to the expense you want to change.
2. Update the description, amount, and/or category in the inline fields.
3. Click the **check** icon to save, or the **X** icon to cancel without saving.

### Deleting an Expense
1. In the **Expenses** list, click the **delete (trash)** icon next to the expense.
2. The expense is removed immediately, and totals recalculate.

### Reading the Summary
- **Monthly Salary** — your saved salary amount.
- **Total Expenses** — the sum of every logged expense.
- **Disposable Income** — salary minus total expenses. This turns red if your expenses exceed your salary.


---



---

## Sources
This documentation was produced from direct inspection of the project's actual source files (`App.js`, `App.css`, `package.json`, `index.js`, `index.html`, and related CRA scaffolding files), not inferred from the repository name.
