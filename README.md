# Money Tracker

A personal finance app for Android that works fully offline. It tracks money across any wallets you set up (banks, e-wallets, cash), along with spending, budgets, loans, investments, tithes and savings goals. Everything is stored on the phone; there is no login and no server.

<p align="center">
  <img src="docs/screenshots/home-garden.png" width="250" alt="Home in the Country Garden palette: greeting, wallet cards stacked over the total balance with this month's in, out and left, a guilt-free money ring and a Heads up list">
  <img src="docs/screenshots/quick-add.png" width="250" alt="Quick add sheet with a number pad showing 175 pesos, recent categories and wallets">
  <img src="docs/screenshots/activity-noir.png" width="250" alt="Activity page in the Gothic Noir palette with search, type filters and entries grouped by day">
</p>
<p align="center">
  <img src="docs/screenshots/money-lemon.png" width="250" alt="Money page in the Lemon Coast palette with Wallets, Investments and Loans tabs and coloured wallet cards">
  <img src="docs/screenshots/plan-sea.png" width="250" alt="Plan page in the Midnight Sea palette showing budget cards with a line marking where spending should be today">
  <img src="docs/screenshots/settings-sage.png" width="250" alt="Settings page in the Sage palette showing the palette picker">
</p>

<sub>Screenshots use sample data.</sub>

## Features

**Getting around**
- Five pages with named tabs: Home, Activity, Money, Plan and Insights. Swipe sideways to move between them.
- A full Settings page behind the gear, with its own pages for categories and budgets.
- A first-run setup asks for your name, where you keep your money and how much is in each, whether to track tithes, your guilt-free percentage and a palette. It can be run again later.

**Adding entries**
- Tap the floating + for quick add: a number pad, your most recent categories and wallets already picked, so a typical expense takes three taps.
- Hold the + for shortcuts to Expense, Income, Transfer and Cash out. Drag it to either side of the screen.
- The full form covers everything else: transfers with fees, lending, borrowing, investments and tithes, plus editing and deleting.

**Home**
- A greeting, your wallets stacked over the total balance, and this month's money in, out and left.
- Guilt-free money shown as a ring.
- A Heads up list of what needs attention: budgets that are nearly used up, goals that are due, people who owe you or whom you owe, the tithe still to give, and a backup reminder.

**Wallets and balances** (Money page)
- Add any number of wallets (BPI, Maya, GoTyme, cash…), each with its own name and colour, and reorder them.
- Choose which wallets show in the stack on Home; the total always counts every wallet.
- Tap a wallet to see its balance, this month's in and out, and every transaction made with it.
- A wallet can be deleted once it's empty; its past transactions stay in your records.
- Balances update automatically with every entry. Editing or deleting an entry reverses its effect.

**Loans** (Money page)
- Money you lent and money you owe (utang) are grouped per person. Names match regardless of capitals or spacing.
- Partial payments can go into any wallet, so a loan made from Maribank can be repaid in cash. You can forgive the rest of a loan.
- A "before I used this app" switch for old loans: logging one doesn't change your balance, but payments do.

**Investments** (Money page)
- Money you put into an investment comes out of the wallet you paid from.
- Cash-outs fill a progress bar until you get your money back, then the card shows "Your investment has returned!" and the total you've earned.
- Profit after break-even counts as income, so it feeds the tithe guide and guilt-free money.

**Planning** (Plan page)
- Weekly (Monday–Sunday) or monthly budgets per category. Each card shows what's left and has a line marking where your spending should be today.
- A goals list for things you're saving for or need to pay. It doesn't affect your balances.
- Guilt-free money: a percentage of every income (5% by default) set aside for treats, adjusted with + and − buttons in Settings.
- Tithes and offerings with a 10% guide based on the month's income. Tithes can be turned off.

**Activity and Insights**
- Search entries by name, note, category, wallet or amount, and filter by spending, income, transfers, loans, investments or tithes.
- Insights compares money in and out by day, week or month, shows where it went against your budgets, and can step back through past weeks, months and years.

**Look and feel**
- Five palettes: Country Garden, Gothic Noir, Lemon Coast, Midnight Sea and Sage, plus Auto, which follows the phone's light or dark mode. Picking one spreads the new colours out from your finger.
- Fonts (Familjen Grotesk and Hanken Grotesk) are bundled, so the app looks the same offline.

**Your data**
- Backup and restore through the Android share sheet, or by copying the backup as text.
- Older data formats and backups are upgraded automatically, with balances unchanged.

## How it's built

| Part | Tech |
|---|---|
| App | One HTML file with plain CSS and JavaScript, no framework (`www/index.html`) |
| Storage | `localStorage` on the device |
| Android wrapper | [Capacitor](https://capacitorjs.com/) 8, using the Filesystem, Share, App and Status Bar plugins |
| Charts | Hand-drawn on `<canvas>`, no chart library |
| Build | GitHub Actions builds the APK with Gradle; no Android Studio needed |

The app is a web page running inside a native Android shell. All the logic runs in JavaScript: the balance math, transfers and fees, loan grouping, investment payback and profit, budgets, palettes and the data migrations.

## Running it

**In a browser:** open `www/index.html`. Everything except the Android share sheet works.

**As an Android app:**
```bash
npm install
npx cap sync android
cd android && ./gradlew assembleDebug
```
The APK is written to `android/app/build/outputs/apk/debug/`. Every push to this repo also builds it in the **Actions** tab.

## Project layout

```
www/index.html          the whole app
www/fonts/              bundled Familjen Grotesk and Hanken Grotesk (OFL)
capacitor.config.json   app id and name
android/                native Android project generated by Capacitor
docs/screenshots/       images used in this README
```

## Author

Made by Chum ([@Chumpi56](https://github.com/Chumpi56)).
