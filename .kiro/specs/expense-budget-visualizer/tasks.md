# Implementation Plan

## Overview

Build the Expense & Budget Visualizer as three files (`index.html`, `css/styles.css`, `js/app.js`) in eight sequential groups. Work proceeds from project scaffolding through markup, styling, data layer, form logic, rendering, chart init, and finally end-to-end manual verification.

## Tasks

- [x] 1. Set up project file structure
  - [x] 1.1. Create `index.html` with HTML5 boilerplate, `<meta charset>`, `<meta viewport>`, `<title>`, and `<link>` to `css/styles.css`
    _Requirements: 6.1, 6.3_
  - [x] 1.2. Add the Chart.js CDN `<script>` tag to `index.html` (before `js/app.js` script tag)
    _Requirements: 6.5_
  - [x] 1.3. Create empty placeholder files `css/styles.css` and `js/app.js`
    _Requirements: 6.3_

- [x] 2. Build the HTML markup skeleton
  - [x] 2.1. Add `.app-wrapper` div wrapping all four panel sections
    _Requirements: 7.2_
  - [x] 2.2. Add `.balance-banner` section with a heading and `<span id="balance-amount">` inside `.app-wrapper`
    _Requirements: 3.1_
  - [x] 2.3. Add `.form-panel` div with `<form id="expense-form">` containing `#input-name`, `#input-amount`, `#input-category` (Food/Transport/Fun options), submit button, and hidden `<p id="form-error">`
    _Requirements: 1.1, 1.3_
  - [x] 2.4. Add `.list-panel` div containing `<ul id="transaction-list">` and `<p id="empty-state">` with "No expenses added yet" text
    _Requirements: 2.1, 7.3_
  - [x] 2.5. Add `.chart-panel` div containing `<canvas id="spending-chart">`
    _Requirements: 4.1_

- [x] 3. Implement CSS layout and visual styles
  - [x] 3.1. Define CSS custom properties `--color-food`, `--color-transport`, `--color-fun` and base reset and typography rules
    _Requirements: 7.1_
  - [x] 3.2. Style `.app-wrapper` as a two-column CSS Grid; make `.balance-banner` and `.chart-panel` span both columns; set `max-width` and center to prevent horizontal scroll
    _Requirements: 7.2_
  - [x] 3.3. Style `.balance-banner` with prominent font size, background color, and padding
    _Requirements: 7.1_
  - [x] 3.4. Style `.form-panel` inputs, labels, submit button, and `#form-error` (hidden by default with `display: none`)
    _Requirements: 1.3, 7.1_
  - [x] 3.5. Style `.list-panel` with fixed `max-height` and `overflow-y: auto` for independent scrolling; style `#empty-state` as muted placeholder text
    _Requirements: 2.2, 7.3_
  - [x] 3.6. Style each transaction `<li>` to show name, amount, and category on one row with delete button right-aligned; apply category color accent via CSS custom properties
    _Requirements: 2.1, 7.1_
  - [x] 3.7. Style `.chart-panel` with centered content and appropriate canvas dimensions
    _Requirements: 4.1, 7.1_

- [ ] 4. Implement core data layer in `js/app.js`
  - [ ] 4.1. Open IIFE wrapper; declare `const STORAGE_KEY = "ebv_transactions"` and `let transactions = []`
    _Requirements: 6.1, 6.2_
  - [ ] 4.2. Implement `saveTransactions()`: JSON-serialize `transactions` and write to `localStorage`; wrap in try/catch and silently ignore write failures
    _Requirements: 5.2_
  - [ ] 4.3. Implement `loadTransactions()`: parse `localStorage[STORAGE_KEY]` inside try/catch; fall back to empty array on any error; call `render()`
    _Requirements: 5.1_
  - [ ] 4.4. Implement `addTransaction(name, amount, category)`: push new object with `id: Date.now().toString()`, call `saveTransactions()`, call `render()`
    _Requirements: 1.2_
  - [ ] 4.5. Implement `deleteTransaction(id)`: splice matching transaction by id, call `saveTransactions()`, call `render()`
    _Requirements: 2.4_

- [ ] 5. Implement form validation and submission
  - [ ] 5.1. Implement `validateForm()`: read field values; return `{ valid: false, error: "..." }` for empty name, empty amount, or amount ≤ 0; otherwise return `{ valid: true }`
    _Requirements: 1.3_
  - [ ] 5.2. Implement `handleFormSubmit(event)`: call `event.preventDefault()`, run `validateForm()`; on failure show error in `#form-error`; on success hide error, call `addTransaction()`, reset the form
    _Requirements: 1.2, 1.3, 1.4_
  - [ ] 5.3. Attach `handleFormSubmit` to the `submit` event of `#expense-form`
    _Requirements: 1.2_

- [ ] 6. Implement render functions
  - [ ] 6.1. Implement `renderBalance()`: sum all `transactions[i].amount` values and write formatted currency string to `#balance-amount`
    _Requirements: 3.1, 3.2, 3.3_
  - [ ] 6.2. Implement `renderList()`: clear `#transaction-list` innerHTML; toggle `#empty-state` visibility; build one `<li>` per transaction with name, formatted amount, category label, and a `<button data-id="...">` wired to `deleteTransaction`
    _Requirements: 2.1, 2.3, 7.3_
  - [ ] 6.3. Implement `renderChart()`: compute per-category totals; filter zero-total categories; update `chart.data.labels`, `chart.data.datasets[0].data`, and `chart.data.datasets[0].backgroundColor`; call `chart.update()`
    _Requirements: 4.1, 4.2, 4.3, 4.4_
  - [ ] 6.4. Implement `render()`: call `renderBalance()`, `renderList()`, and `renderChart()` in sequence
    _Requirements: 3.2, 4.2_

- [ ] 7. Initialise the Chart.js pie chart
  - [ ] 7.1. Implement `initChart()`: guard with `typeof Chart === "undefined"` check; if Chart.js is available create a `new Chart` Pie instance on `#spending-chart` with empty data and legend enabled; return the instance or `null`
    _Requirements: 4.1, 4.4, 6.5_
  - [ ] 7.2. Call `initChart()` once at startup into module-scoped `let chart`; add `if (!chart) return` guard at the top of `renderChart()`
    _Requirements: 4.1, 6.5_

- [ ] 8. Wire startup and verify end-to-end behaviour
  - [ ] 8.1. At the bottom of the IIFE call `loadTransactions()` to hydrate from `localStorage` and trigger the first `render()`
    _Requirements: 5.1_
  - [ ] 8.2. Open `index.html` in Chrome and manually verify: validation errors show for each blank/invalid case; a valid submission updates list, balance, and chart; delete removes item and updates all three regions; page reload restores all data; deleting all items shows empty state and $0.00
    _Requirements: 1.2, 1.3, 1.4, 2.4, 3.2, 4.2, 5.1, 5.2, 7.3_
  - [ ] 8.3. Repeat manual verification in Firefox, Edge, and Safari
    _Requirements: 6.4_

## Notes

- Tasks within the same wave may be worked in parallel; tasks in later waves depend on earlier waves completing first.
- All implementation is vanilla JS — no npm, no build step, no test runner needed.
- The Chart.js CDN URL to use: `https://cdn.jsdelivr.net/npm/chart.js`

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2", "1.3"] },
    { "id": 1, "tasks": ["2.1", "2.2", "2.3", "2.4", "2.5"] },
    { "id": 2, "tasks": ["3.1", "3.2", "3.3", "3.4", "3.5", "3.6", "3.7"] },
    { "id": 3, "tasks": ["4.1", "4.2", "4.3", "4.4", "4.5"] },
    { "id": 4, "tasks": ["5.1", "5.2", "5.3", "6.1", "6.2", "6.3", "6.4", "7.1", "7.2"] },
    { "id": 5, "tasks": ["8.1", "8.2", "8.3"] }
  ]
}
```
