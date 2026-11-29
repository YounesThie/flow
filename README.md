<p align="center">
  <img src="logo-1024.png" width="112" alt="FLOW logo"/>
</p>

<h1 align="center">FLOW</h1>

<p align="center">
  <strong>Your money, finally in flow.</strong><br>
  A private budget tracker that tells you what you can spend, what you'll save, and where it all goes.
</p>

<p align="center">
  <a href="https://younesthie.github.io/flow/"><strong>Open the app</strong></a> ·
  <a href="#install">Install</a> ·
  <a href="#features">Features</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <img src="screenshots.png" alt="FLOW on iPhone: welcome screen, overview, spending, Can I afford this?, and trends"/>
</p>

## Why FLOW?

Most budget apps want an account, your bank login and a subscription. FLOW wants none of that.

- **Private.** No account, no ads, no tracking. Your data never leaves your device.
- **Works offline.** Once opened, FLOW runs without internet.
- **Made for real budgets.** Fixed costs that repeat every month, day-to-day spending you log as it happens, and income that can be fixed, change every month, or be paid by the hour.
- **Free.** No subscription, no premium tier.

## Features

### See your month at a glance
- **The spending card.** A soft, glowing card in the colors of your spending categories. The glow grows as you spend and drifts slowly, and the card tilts with your phone.
- **This month.** Income, what you spent, what you can expect by month end, and what's left compared to your savings goal.
- **Flow line.** A chart of how your balance moves through the month.
- **Spending by category,** with optional monthly budgets per category.

### Can I afford this?
Type a price and FLOW answers right away: *Yes, easily*, *Yes, but it eats into your savings goal*, *Only with money you saved*, or *Not right now*. Choose this month or next, pay at once or in 3, 6 or 12 parts, and add it as an expense or start saving for it in one tap.

### Import from your bank
Export a CSV from your online banking and FLOW sorts it into categories for you. Works with Sparkasse (CSV-CAMT), Volksbank, ING, DKB and most other German banks.
- Smart categories from the merchant name (REWE goes to Food, DB to Transport, Netflix to Subscriptions, and so on)
- Learns from the categories you correct
- Skips duplicates, transfers between your own accounts, pending bookings and costs you already track
- The file is read on your device only. Nothing is uploaded.

### Income and fixed costs
- Recurring income that's **fixed**, **changes monthly** or is **hourly**, with an optional payday
- One-time income for bonuses, gifts or side jobs
- Fixed costs grouped by category, with a per-month switch to skip one without deleting it
- Changes and end dates never rewrite past months

### Day-to-day spending
- **Quick add** chips for things you buy often, plus home screen shortcuts for adding an expense or income
- **Search** by name or note, filter by category, or search across all months
- Per-day average, days left, and comparison with last month

### Savings
- A monthly savings goal
- **Pots** for trips, a new phone or a safety net, each with its own target and progress

### Trends and insights
- 6-month charts for spending, income and savings
- A monthly summary with your biggest categories and purchases
- Category details with a 6-month history and budget tracking

### Made to feel at home
- **Liquid Glass design** in the style of iOS 26: floating glass controls, a tab bar that slims down while you scroll, and edges that catch the light
- **Light and dark mode,** or follow your phone
- **Swipe** between months, jump back with **Today**, and **undo** any delete
- **Custom categories,** plus renaming and recoloring the built-in ones
- A guided **setup** and feature tour on first launch
- **Backup and restore,** and export everything as CSV

### Accessible
- All text meets WCAG AA contrast in light and dark mode
- Works with keyboard and screen readers
- Respects your phone's *Reduce motion* setting

## Install

FLOW is a Progressive Web App. It installs straight from the browser, no app store needed.

**iPhone (Safari):** open the app, tap the Share button, then *Add to Home Screen*.

**Android (Chrome):** open the app, tap the three-dot menu, then *Add to Home screen* or *Install app*.

Once installed it opens full screen, works offline and updates itself. When a new version is ready, FLOW shows a banner; tap it to reload.

> Your data lives in your browser's storage on that device. Use **Settings → Download backup** before switching phones or clearing your browser data.

## Tech

- Vanilla JavaScript, HTML and CSS. No frameworks, no dependencies, no build step.
- The whole app is a single `index.html`.
- `localStorage` for your data, a service worker for offline use.
- The glass lens effect uses SVG filters in Chrome-based browsers. Safari gets the same look without the bending.

## License

MIT. Do whatever you want with it.
