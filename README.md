# Table Split

A small client-side React app for splitting a restaurant bill among friends.

The app lets you add people, add bill items, assign each item to one or more people, split shared items evenly, add tax and tip, and see what each person owes.

## Running Locally

```bash
npm install
npm run dev
```

Then open the local URL printed by Vite.

## Product Decisions

- Kept the app one-page and mobile-first because the main use case is standing around a dinner table with the check.
- Made item assignment the core interaction: each item has clear person buttons, an `Everyone` shortcut, and a split preview.
- Distributed tax and tip proportionally based on each person's assigned item subtotal.
- Added warnings for unassigned priced items so partial totals are not mistaken for final totals.
- Kept summary cards detailed enough to be trusted, including each person's item shares.
- Used local React state only. No backend, accounts, persistence, or payment integration.

## Assumptions And Tradeoffs

- Shared items split evenly among assigned people. Custom weighted splits are out of scope.
- Tax is entered as a dollar amount from the check.
- Tip can be entered as a percent or dollar amount.
- Unassigned items, plus their proportional share of tax/tip, are excluded from person totals until assigned.
- Calculations keep full precision internally and reconcile displayed final totals to cents.
- The UI favors clarity over density; it is meant for a small group, not a huge receipt.
