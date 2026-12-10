# Requirements Document

## Introduction

The Expense & Budget Visualizer is a client-side web application that lets users record personal expenses, view a running balance, and understand their spending distribution through a live pie chart. It runs entirely in the browser using HTML, CSS, and vanilla JavaScript, with data persisted in `localStorage` so transactions survive page reloads. No backend, build step, or test framework is required.

## Glossary

| Term | Definition |
|---|---|
| **System** | The Expense & Budget Visualizer web application |
| **Transaction** | A single expense entry composed of an item name, a monetary amount, and a category |
| **Category** | One of three fixed expense types: Food, Transport, or Fun |
| **Balance** | The sum of all transaction amounts, displayed as a running total |
| **Chart** | A pie chart that shows the proportion of total spending per category |
| **LocalStorage** | The browser's built-in key-value persistence API used to store transaction data client-side |
| **Transaction List** | The scrollable UI panel that displays all recorded transactions |

---

## Requirements

### Requirement 1: Transaction Input Form

**User Story:** As a user, I want to enter an expense with a name, amount, and category so that I can record where my money is going.

#### Acceptance Criteria

1.1 THE System SHALL provide an input form containing a text field for item name, a numeric field for amount, and a dropdown selector with the options Food, Transport, and Fun.

1.2 WHEN the user submits the form with all fields filled in, THE System SHALL add the new transaction to the Transaction List and persist it to LocalStorage.

1.3 IF the user submits the form with any field empty or the amount field set to a non-positive number, THEN THE System SHALL display an inline validation error and SHALL NOT add the transaction.

1.4 WHEN a transaction is successfully added, THE System SHALL clear all form fields so the user can enter the next expense without manual clearing.

---

### Requirement 2: Transaction List

**User Story:** As a user, I want to see all my recorded expenses in a scrollable list so that I can review what I have entered.

#### Acceptance Criteria

2.1 THE System SHALL display all stored transactions in a scrollable list, showing each transaction's item name, amount, and category.

2.2 WHEN the Transaction List contains more items than the visible viewport allows, THE System SHALL make the list area independently scrollable without affecting the rest of the page layout.

2.3 THE System SHALL render a delete button for each transaction in the Transaction List.

2.4 WHEN the user clicks a transaction's delete button, THE System SHALL remove that transaction from the Transaction List and from LocalStorage.

---

### Requirement 3: Total Balance Display

**User Story:** As a user, I want to see my total spending at a glance so that I know how much I have spent overall.

#### Acceptance Criteria

3.1 THE System SHALL display a Balance figure prominently at the top of the page, calculated as the sum of all transaction amounts.

3.2 WHEN a transaction is added or deleted, THE System SHALL recalculate and update the Balance display immediately without requiring a page reload.

3.3 WHEN there are no transactions, THE System SHALL display a Balance of zero.

---

### Requirement 4: Spending Pie Chart

**User Story:** As a user, I want a visual pie chart of my spending by category so that I can quickly understand where most of my money is going.

#### Acceptance Criteria

4.1 THE System SHALL render a pie chart that shows the proportion of total spending for each of the three categories: Food, Transport, and Fun.

4.2 WHEN a transaction is added or deleted, THE System SHALL update the pie chart automatically to reflect the new category totals.

4.3 WHEN a category has no transactions, THE System SHALL omit that category's slice from the pie chart.

4.4 THE System SHALL display a legend or labels on the chart identifying each category by name and its corresponding color.

---

### Requirement 5: Data Persistence

**User Story:** As a user, I want my transactions to be saved across browser sessions so that I do not lose my data when I close and reopen the page.

#### Acceptance Criteria

5.1 WHEN the user loads or reloads the page, THE System SHALL read all previously stored transactions from LocalStorage and restore the Transaction List, Balance, and Chart to reflect that data.

5.2 WHEN a transaction is added or deleted, THE System SHALL immediately write the updated transaction list to LocalStorage.

---

### Requirement 6: Technology Constraints

**User Story:** As a developer, I want the application to use only HTML, CSS, and vanilla JavaScript with no backend so that it runs as a simple, portable, standalone web page.

#### Acceptance Criteria

6.1 THE System SHALL be implemented using only HTML, CSS, and vanilla JavaScript with no JavaScript frameworks or transpilation step required.

6.2 THE System SHALL store all application data exclusively in browser LocalStorage with no network requests for data persistence.

6.3 THE System SHALL use a single CSS file located at `css/styles.css` and a single JavaScript file located at `js/app.js`.

6.4 THE System SHALL function correctly in current releases of Chrome, Firefox, Edge, and Safari without any browser extensions or plugins.

6.5 WHERE a charting library is needed, THE System SHALL load it via a public CDN `<script>` tag so no local install or build step is required.

---

### Requirement 7: Visual Design and Usability

**User Story:** As a user, I want a clean, readable, and responsive interface so that the application is pleasant and easy to use.

#### Acceptance Criteria

7.1 THE System SHALL apply a consistent visual style with clear typographic hierarchy, adequate contrast, and legible font sizes across all UI elements.

7.2 THE System SHALL lay out the input form, Transaction List, Balance display, and Chart so that all four sections are visible and usable on a standard desktop viewport without horizontal scrolling.

7.3 WHEN the page first loads with no stored transactions, THE System SHALL display empty-state messaging in the Transaction List area indicating that no expenses have been added yet.
