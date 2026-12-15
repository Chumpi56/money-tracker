# Money Tracker

A personal finance app for Android that works fully offline. It tracks money across any wallets you set up (banks, e-wallets, cash), along with spending, budgets, loans, investments, tithes and savings goals. Everything is stored on the phone; there is no login and no server.

<p align="center">
  <img src="docs/screenshots/home-light.png" width="250" alt="Home screen in light mode: account cards stacked like a wallet, total balance, guilt-free money and weekly, monthly and yearly totals">
  <img src="docs/screenshots/home-dark.png" width="250" alt="Home screen in dark mode">
  <img src="docs/screenshots/budgets.png" width="250" alt="Budgets page with weekly and monthly budget cards">
</p>
<p align="center">
  <img src="docs/screenshots/transfer.png" width="250" alt="Transfer form moving money from Maribank to Cash with a 15 peso fee and a preview of both balances">
  <img src="docs/screenshots/person.png" width="250" alt="A person's loan page showing amount lent, paid and still owed">
  <img src="docs/screenshots/insights-dark.png" width="250" alt="Insights page in dark mode with a weekly in-and-out chart and spending by category">
</p>

<sub>Screenshots use sample data.</sub>

## Features

**Wallets and balances**
- Add any number of wallets (BPI, Maya, GoTyme, cash…), each with its own name and colour, and reorder them.
- Choose which wallets show in the stack on Home; the total in front always counts every wallet.
- Tap a wallet to see its balance, this month's in and out, and every transaction made with it.
- A wallet can be deleted once it's empty; its past transactions stay in your records.
- Balances update automatically with every entry. Editing or deleting an entry reverses its effect.

**Entries**
- Expenses and income, with built-in categories plus your own. Custom categories can be renamed or deleted.
- Transfers and withdrawals between accounts. The transfer fee is required and is taken from the source account, and a live preview shows both balances before you save.
- Tithes and offerings, with a 10% guide based on the month's income.

**Loans**
- Money you lent (receivables) and money you owe (utang) are grouped per person. Names match regardless of capitals or spacing.
- Partial payments can go into any account, so a loan made from Maribank can be repaid in cash.
- You can forgive the rest of a loan.
- A "before I used this app" switch for old loans: logging one doesn't change your balance, but payments do.

**Investments**
- Log money you put into an investment; it comes out of the account you paid from.
- Cash-outs fill a progress bar until you get your money back, then the card shows "Your investment has returned!" and the total you've earned.
- Profit after break-even counts as income, so it feeds the tithe guide and guilt-free money.
- Add more to an investment, close it when it's done, and log ones you made before using the app.

**Planning**
- Weekly (Monday–Sunday) or monthly budgets per category. Each budget gets a card that shows what's left and warns as you get close.
- Guilt-free money: a set percentage (5% by default) of every income is put aside for treats.
- A goals list for things you're saving for or need to pay. It doesn't affect your balances.

**Insights**
- In vs. out by day, week or month, and spending by category.
- Budgets are compared against each period. Weekly budgets add up over the month and the year.

**Look and feel**
- Light theme ("Country Garden") and dark theme ("Gothic Noir"). It follows the phone's setting, or you can switch manually.
- Swipe sideways to move between pages: Home, Wallets, Records, Investments, Budgets, Goals, Insights.
- A floating + button: tap to add an entry, hold for a transfer, drag it to either side of the screen.
- Fonts are bundled, so the app looks the same offline.

**Your data**
- Backup and restore through the Android share sheet, or by copying the backup as text.
- Older data formats are upgraded automatically on first launch, with balances unchanged.

## How it's built

| Part | Tech |
|---|---|
| App | One HTML file with plain CSS and JavaScript, no framework (`www/index.html`) |
| Storage | `localStorage` on the device |
| Android wrapper | [Capacitor](https://capacitorjs.com/) 8, using the Filesystem, Share, App and Status Bar plugins |
| Charts | Hand-drawn on `<canvas>`, no chart library |
| Build | GitHub Actions builds the APK with Gradle; no Android Studio needed |

The app is a web page running inside a native Android shell. All the logic runs in JavaScript: the balance math, transfers and fees, loan grouping, investment payback and profit, budgets and the data migrations.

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
www/fonts/              bundled Bricolage Grotesque and Manrope (OFL)
capacitor.config.json   app id and name
android/                native Android project generated by Capacitor
docs/screenshots/       images used in this README
```

## Author

Made by Chum ([@Chumpi56](https://github.com/Chumpi56)).
