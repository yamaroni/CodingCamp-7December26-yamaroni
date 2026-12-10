# Design Document

## Overview

The Expense & Budget Visualizer is a single-page, client-side web application delivered as three files: `index.html`, `css/styles.css`, and `js/app.js`. Chart.js is loaded from a CDN. All state lives in a single in-memory array that is mirrored to `localStorage` on every mutation. The UI has four visual regions — Balance Banner, Input Form, Transaction List, and Pie Chart — that are all rendered from one shared state object whenever the state changes.

### Key Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Charting library | Chart.js (CDN) | Mature, well-documented, supports live `update()`, no install needed |
| State management | Single array + render-on-mutate | Avoids sync bugs; simple enough for vanilla JS |
| ID generation | `Date.now()` string | Unique enough for a local app; no crypto dependency |
| Data format | JSON in `localStorage` key `ebv_transactions` | Human-readable, easy to parse, namespaced key avoids collisions |
| Layout engine | CSS Grid (two-column) | Achieves the four-panel layout without a framework |

---

## Architecture

The entire application is event-driven with no routing. Every user action (form submit, delete click, page load) calls one of three mutator functions, each of which saves state to `localStorage` then calls `render()` to repaint all four UI regions from scratch.

```mermaid
flowchart TD
    A[Page Load] --> B[loadTransactions]
    B --> C[render]

    D[Form Submit] --> E{Validate}
    E -->|invalid| F[showError]
    E -->|valid| G[addTransaction]
    G --> H[saveTransactions]
    H --> C

    I[Delete Button Click] --> J[deleteTransaction]
    J --> H
    H --> C

    C --> C1[renderBalance]
    C --> C2[renderList]
    C --> C3[renderChart]
```

---

## File Structure

```
index.html          ← markup skeleton, CDN script tag
css/
  styles.css        ← all visual styles (single file, Req 6.3)
js/
  app.js            ← all application logic (single file, Req 6.3)
```

---

## Components and Interfaces

### index.html — Markup Skeleton

The HTML file provides element IDs that `app.js` targets. It does not contain any inline scripts or styles beyond the CDN `<script>` tag for Chart.js.

**Key element IDs:**

| ID | Element | Purpose |
|---|---|---|
| `#balance-amount` | `<span>` inside the banner | Displays the total balance |
| `#expense-form` | `<form>` | The input form |
| `#input-name` | `<input type="text">` | Item name field |
| `#input-amount` | `<input type="number">` | Amount field |
| `#input-category` | `<select>` | Category dropdown (Food / Transport / Fun) |
| `#form-error` | `<p>` | Inline validation error message |
| `#transaction-list` | `<ul>` | Scrollable list of transaction items |
| `#empty-state` | `<p>` inside the list panel | Shown when list is empty (Req 7.3) |
| `#spending-chart` | `<canvas>` | Chart.js render target |

### css/styles.css — Visual Layer

Implements the two-column grid layout and all visual rules. No JavaScript logic.

**Layout structure:**

```
.app-wrapper (CSS Grid, 2 columns)
├── .balance-banner     (full-width, col-span 2)
├── .form-panel         (left column)
├── .list-panel         (right column, scrollable)
└── .chart-panel        (full-width, col-span 2)
```

**Category color tokens (also used by Chart.js):**

| Category | CSS custom property | Hex value |
|---|---|---|
| Food | `--color-food` | `#FF6384` |
| Transport | `--color-transport` | `#36A2EB` |
| Fun | `--color-fun` | `#FFCE56` |

### js/app.js — Application Logic

All logic lives in one IIFE to avoid polluting the global scope.

#### Data Model

```js
// Transaction object shape
{
  id: string,        // Date.now().toString()
  name: string,      // item name, non-empty
  amount: number,    // positive float, two decimal places stored
  category: string   // "food" | "transport" | "fun"
}

// LocalStorage key
const STORAGE_KEY = "ebv_transactions";

// In-memory state
let transactions = [];   // array of Transaction objects
```

#### Function Inventory

| Function | Signature | Responsibility |
|---|---|---|
| `loadTransactions` | `() → void` | Read `localStorage`, populate `transactions`, call `render` |
| `saveTransactions` | `() → void` | Serialize `transactions` to `localStorage` |
| `addTransaction` | `(name, amount, category) → void` | Push new object, save, render |
| `deleteTransaction` | `(id) → void` | Splice by id, save, render |
| `validateForm` | `() → { valid, errors }` | Return validation result without side effects |
| `render` | `() → void` | Orchestrate `renderBalance`, `renderList`, `renderChart` |
| `renderBalance` | `() → void` | Sum amounts, write to `#balance-amount` |
| `renderList` | `() → void` | Clear `#transaction-list`, build `<li>` nodes, toggle empty state |
| `renderChart` | `() → void` | Compute category totals, call `chart.data = …; chart.update()` |
| `initChart` | `() → Chart` | Create and return a Chart.js `Pie` instance on `#spending-chart` |
| `handleFormSubmit` | `(event) → void` | Prevent default, validate, add or show error |
| `handleDeleteClick` | `(event) → void` | Read `data-id` from button, call `deleteTransaction` |

---

## Data Models

### Transaction (runtime + storage)

```js
{
  "id": "1733820000000",
  "name": "Lunch at café",
  "amount": 12.50,
  "category": "food"
}
```

### LocalStorage payload

```js
// localStorage["ebv_transactions"]
JSON.stringify([Transaction, Transaction, ...])
```

Stored categories are lowercase strings (`"food"`, `"transport"`, `"fun"`). Display labels are capitalized at render time.

### Chart data shape (passed to Chart.js)

```js
{
  labels: ["Food", "Transport", "Fun"],   // only categories with amount > 0
  datasets: [{
    data: [45.00, 20.00, 15.00],          // totals in same order as labels
    backgroundColor: ["#FF6384", "#36A2EB", "#FFCE56"]
  }]
}
```

---

## Page Layout (Wireframe)

```
┌──────────────────────────────────────────────────┐
│  💰  Total Balance: $80.50          [banner]      │
├─────────────────────┬────────────────────────────┤
│  Add Expense        │  Transactions              │
│  ─────────────────  │  ────────────────────────  │
│  Item Name [ ]      │  • Lunch      $12.50  Food │
│  Amount    [ ]      │  • Bus        $2.00  Trans  │
│  Category  [v]      │  • Movie     $10.00  Fun   │
│  [Add Expense]      │  • ...        (scrollable) │
├─────────────────────┴────────────────────────────┤
│  Spending by Category   [Pie Chart + Legend]      │
└──────────────────────────────────────────────────┘
```

---

## Error Handling

| Scenario | Behavior |
|---|---|
| Form submitted with empty name | Show error: "Please enter an item name." |
| Form submitted with empty amount | Show error: "Please enter an amount." |
| Form submitted with amount ≤ 0 | Show error: "Amount must be greater than zero." |
| `localStorage` read fails (quota, private mode) | Catch exception, start with empty array, continue normally |
| `localStorage` write fails | Catch exception silently; in-memory state is still correct for the session |
| Chart.js CDN fails to load | `initChart` guard: skip chart init, leave canvas blank; list and balance still work |

Validation errors are shown in `#form-error`. The element is hidden by default (`display: none`) and shown only when an error is active. It is cleared and hidden again when the user next submits successfully.

---

## Rendering Strategy

`render()` is a full repaint of all three regions. It runs in under 1 ms for realistic transaction counts (< 1 000 items) so there is no need for incremental DOM diffing.

```
render()
  └── renderBalance()   O(n) sum
  └── renderList()      O(n) DOM rebuild
  └── renderChart()     O(3) category aggregation + Chart.js update
```

Chart.js's built-in `chart.update()` animates data transitions automatically, satisfying the "responsive UI" NFR.

---

## Testing Strategy

No test framework is required (NFR-1). Testing is done manually in the browser:

| Test Area | Manual Verification Steps |
|---|---|
| Form validation | Submit with each field blank; submit with amount = 0 and amount = -5 |
| Add transaction | Fill all fields, submit; verify list item appears, balance updates, chart slice appears |
| Delete transaction | Click delete; verify item removed from list, balance recalculates, chart slice shrinks or disappears |
| Persistence | Add items, reload page; verify all items, balance, and chart are restored |
| Empty state | Delete all items; verify empty-state message and balance shows $0.00 |
| Browser compat | Open `index.html` in Chrome, Firefox, Edge, Safari; verify layout and chart |

For the charting behavior, visual inspection against known inputs (e.g., $50 Food + $50 Transport → two equal slices) is sufficient given the simplicity of the aggregation logic.

---

## Correctness Properties

The core behaviors of this application are CRUD operations against a flat array and DOM mutations that depend on browser APIs (`localStorage`, `HTMLCanvasElement`). Property-based testing is not the right fit here; the manual browser test matrix in the Testing Strategy section covers all acceptance criteria through concrete example-based checks.

### Property 1: Balance equals sum of all transaction amounts

For any set of transactions, the displayed balance must always equal the arithmetic sum of every transaction's amount field — including after any sequence of adds and deletes.

**Validates: Requirements 3.1, 3.2, 3.3**

### Property 2: Chart category totals equal sum of matching transactions

For each category (Food, Transport, Fun), the value passed to the chart for that category must equal the sum of amounts of all transactions whose category matches — and zero-total categories must be excluded from the chart data.

**Validates: Requirements 4.1, 4.2, 4.3**
