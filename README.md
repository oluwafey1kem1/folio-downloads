<img src="images/icon.png" width="88" alt="Folio app icon">

# Folio

A personal finance app for Android that keeps your records on your phone. Track spending, income, budgets and subscriptions, and
see what is due on a paper calendar whose pages turn.

**Public test version 3.2** · Android 10 or later · Free, no account, no ads

### [⬇ Download Folio.apk](https://github.com/oluwafey1kem1/folio-downloads/releases/latest/download/Folio.apk)

[How to install](docs/INSTALL.md) · [What to test](docs/TESTING.md) · [Report a bug](https://github.com/oluwafey1kem1/folio-downloads/issues/new/choose) · [All versions](https://github.com/oluwafey1kem1/folio-downloads/releases)

> **This is a test version.** There is no export yet, and uninstalling deletes your records. Do not make it the only record of your
> money.

| Overview | Calendar | Insights |
|---|---|---|
| <img src="images/overview.png" width="240" alt="Overview: spent this month, what is left of the budget, income against expenses"> | <img src="images/calendar.png" width="240" alt="Calendar: a paper month with subscriptions on the days they are due"> | <img src="images/insights.png" width="240" alt="Insights: spending compared with last month and over six months"> |
| **Subscriptions** | **Activity** | **Welcome** |
| <img src="images/subscriptions.png" width="240" alt="Subscriptions: what each one costs and when it is due"> | <img src="images/activity.png" width="240" alt="Activity: every transaction by day, with search and filters"> | <img src="images/welcome.png" width="240" alt="Welcome screen with the choice to start or explore sample data"> |

*Screenshots show Folio 3.1 with its built-in sample data.*

## What works

- **Spending, income and transfers**, with people, categories and search
- **Budgets** for the month, and what is left of them
- **Subscriptions** that record their own payments on the day they are due, with reminders
- **Calendar** of what is due and what was spent
- **Insights**: six months side by side, and payments that seem to repeat
- **Currencies**: naira by default. Amounts convert with daily reference rates, and also work offline
- **Updates**: Folio tells you when there is a new version, and installs it when you tap Update
- **Three looks**: Solid, Frosted Glass and Liquid Glass, and two home screen widgets

## What is experimental

- **Statement import** from PDF, Excel `.xlsx`, CSV or a photo. Tested with one real statement, an OPay Excel export, and with made-up
  ones. You review every row before anything is added.
- **Photos and scans.** A blurred or creased page can be misread.
- **Phones other than the test ones.** Most testing so far was on Android emulators. [Tell us how it runs on yours.](https://github.com/oluwafey1kem1/folio-downloads/issues/new/choose)
- **Tablets.** It runs, but the layout stretches.

## What does not work yet

- **Connecting your bank.** Folio has a Connected accounts screen, but its link to [Mono](https://mono.co) is **not connected to a live
  production account**. It has only been tested against a pretend bank. Leave that screen alone for now and import a statement
  instead.
- **Export, cloud sync and moving to iPhone.** None exists.

## Privacy

Your records stay on your phone. Statements are read on the phone and never uploaded. Folio goes online only for exchange rates and
to look for newer versions, which send nothing about you. [Details](PRIVACY.md)

## Is this download genuine?

Each release lists a SHA-256 checksum, and Android accepts an update only if it is signed with Folio's key. [How to check](docs/VERIFY.md)

---

Folio's source code is not public. This repository holds the app, its instructions and its bug reports.
Made by [Ikey](https://ikey.framer.wiki). [Open-source notices](licenses/THIRD_PARTY.md)
