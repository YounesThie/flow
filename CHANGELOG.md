# Changelog

All notable changes to FLOW. Newest first.

To get the newest version on your phone, open the app once while online. When an update is ready, FLOW shows a banner; tap it to reload.


## v2.1.3 · Smoother on phones
*29 Nov 2026*

### Fixed
- **Much smoother scrolling on phones.** The motion sensor made the whole page redraw many times a second. Now only the glass controls react to it, a few times a second, and never while you scroll. In testing on a simulated slower phone, scrolling went from about 24 to a steady 60 frames per second.
- **The spending card** pauses its moving colors while it is off screen or while you scroll, and its colors are drawn in a way the graphics chip handles easily. It looks the same as before.

## v2.1.2 · Safer input
*29 Nov 2026*

### Fixed
- **Currency** must be letters or a currency sign (like €, $, CHF, kr, zł or R$). Numbers and stray punctuation like "0" or "." are refused, in Settings and in setup.
- **Amounts** are checked everywhere: no zero, negative or absurd values (the limit is 9.999.999), with a clear message saying what's wrong. Typing the currency along with the number, like "12 €", now works.
- **Names** need at least one letter, number or emoji, so an entry can't be called "." or "!?".
- **Categories** can't share a name.
- **Dates** must be between 2000 and 2100.
- **Hours** are limited to what fits in a month.
- Restoring a damaged backup cleans up invalid currencies and negative or oversized amounts.

## v2.1.1 · Tab bar fix
*29 Nov 2026*

### Fixed
- The tab bar now stays slim while you scroll down, instead of growing back as soon as the scrolling slows. It expands again when you scroll up, reach the top, or switch tabs.

## v2.1 · A new first impression
*29 Nov 2026*

### New
- **Redesigned welcome.** The FLOW logo draws itself in over softly drifting colors, with a quick look at what makes FLOW different: private, no account, works offline, free.
- **Feature tour.** Five swipeable cards with live previews: the spending card, "Can I afford this?", bank import, savings pots and privacy. Skip it anytime.
- **Celebration at the end.** Confetti, plus your daily spending budget worked out from what you just entered.

### Changed
- The setup steps match the Liquid Glass look, with capsule buttons and a cleaner progress bar.
- Animations respect your phone's "Reduce motion" setting.
- Works on small screens down to the first iPhone SE.

## v2.0 · Liquid Glass
*29 Nov 2026*

### Changed
- **New Liquid Glass design** in the style of iOS 26. Controls are now made of glass that floats above your content.
- **No more header bar.** The month switcher, Today and Settings float as glass capsules, and your content scrolls underneath them.
- **Floating tab bar** that slims down to icons while you scroll and grows back when you scroll up.
- **Light that moves.** The glass edges catch the light and shift as you tilt your phone.
- **Lens effect.** In Chrome-based browsers, the glass bends whatever passes behind it, like real glass.
- **Floating sheets** with big round corners that sit inside the screen edges.
- Capsule-shaped buttons, segment controls and search, and rounder cards and fields everywhere.

### Unchanged on purpose
- Lists, numbers and the spending card stay solid, so everything is as easy to read as before. All text still meets WCAG AA contrast in light and dark mode.

### Fixed
- The header fits on very small phones, even with the Today button showing.

## v1.9 · Import from bank
*29 Nov 2026*

### New
- **Import from bank.** Export your transactions as CSV from online banking and pick the file in Settings → Import from bank. Works with Sparkasse (CSV-CAMT), Volksbank, ING, DKB and most other German banks.
- **Smart categories.** Imports guess the category from the merchant (REWE → Food, DB → Transport, Netflix → Subscriptions, and many more). PayPal payments show the real shop name instead of "PayPal Europe".
- **Learns from you.** Change a category once in the preview and the next import remembers it.
- **Preview before importing.** Every transaction can be ticked, unticked or recategorized, with filters for expenses and income.

### Design
- **New app icon.** The flow line rising through the month, with your category colors glowing behind it. Includes proper icons for iPhone, Android and the browser tab.

### Safety
- Transactions already in your fixed costs or income, transfers between your own accounts, pending bookings and likely duplicates are left unticked, with a note saying why.
- Importing the same file twice never adds anything twice.
- The whole import can be undone in one tap.
- The file is read on your device only. Nothing is uploaded.


## v1.8 · Can I afford this?
*29 Nov 2026*

### New
- **"Can I afford this?" calculator** on the Overview. Type a price and get an instant answer: *Yes, easily*, *Yes, but it eats into your savings goal*, *Only with money you saved*, or *Not right now*.
- Choose **this month or next month**, and **pay at once or in 3, 6 or 12 parts**.
- Shows what you'd have left, how many days of your usual spending the price equals, and how many months it would take to save up for it.
- **Add as expense** or **Save up for it** straight from the result, with the form already filled in.


## v1.7 · Search, categories and light mode
*29 Nov 2026*

### New
- **Light mode.** Choose System, Light or Dark in Settings.
- **Flow line.** A chart of how your balance moves through the month.
- **Search and filters** for expenses: search by name or note, filter by category, or search across all months.
- **Custom categories.** Add your own, and rename or recolor the built-in ones.
- **Ended items.** Recurring income and costs can end in a given month without touching past months.
- **Payday.** Set the day your income arrives.

### Improved
- All text now meets WCAG AA contrast in both light and dark mode.
- Search stays fast with thousands of entries.
- The undo message now sits above open dialogs, so it can always be tapped.
- Form errors disappear as soon as you start typing.

### Tested
- Stress tested with about 1,600 random actions, invalid input and 6,000 entries, with no errors.


## v1.6 · Navigation and undo
*29 Nov 2026*

### New
- **Undo** after deleting or changing something.
- **Swipe** left and right to change months, with a slide animation.
- **Today button** to jump back to the current month.
- **Update banner** when a new version of FLOW is available.


## v1.5 · The spending card
*29 Nov 2026*

### New
- **A new spending card** inspired by Apple Card: a pale card with a soft glow in the colors of your spending categories. The glow grows as you spend more.
- The colors slowly drift and move, the card tilts when you move your phone, and it ripples when you tap it.


## v1.4 · Redesign
*29 Nov 2026*

### Changed
- **New design** in the Apple style: system font, grouped lists, cleaner navigation and calmer colors.

### Fixed
- Dropdowns and the date picker are readable in dark mode.


## v1.3 · Flexible income, quick add and savings pots
*27 Nov 2026*

### New
- **Variable and hourly income.** Mark income as fixed, varying or hourly, and enter the real pay or hours each month.
- **Quick add.** Add expenses with one tap from chips for things you buy often, plus home screen shortcuts for adding an expense or income.
- **Savings pots.** Put money aside for specific goals and track each pot's progress.


## v1.2 · Polish and reliability
*27 Nov 2026*

### Fixed
- Amounts with a comma (like 12,50) are read correctly.
- Better keyboard and screen reader support.
- The app no longer slows down the longer it stays open.
- Offline mode caches files reliably.
- Having FLOW open in two tabs no longer overwrites your data.


## v1.1 · First fixes
*27 Nov 2026*

### Fixed
- Amounts are formatted properly for your currency and language.
- New entries get the right date shortly after midnight.
- Various layout and interface fixes from the first review.


## v1.0 · First release

- Overview, income, fixed and variable expenses, trends and monthly summaries.
- Works offline and installs as an app (PWA). All data stays on your device.
