# Shiftnotch

An iPhone app for shift workers. Log a shift in two taps and know what the week is worth before payday.

**[Download on the App Store](https://apps.apple.com/au/app/shiftnotch-work-hours-pay/id6838582020)** · [Website](https://shiftnotch.com) · Free, with an optional Pro upgrade · iOS 17 or later

> The app's source code is private. This repository holds the website: support, privacy policy, terms and the account email pages.

## Features

- **Quick logging:** double-tap the back of your iPhone to open the Quick Log card, then clock in or out.
- **Pay estimates:** casual loading, Saturday and Sunday penalties, public holidays, evening rates, and daily or weekly overtime.
- **Multiple employers:** each with its own colour and rates.
- **Pay cycles:** hours and estimated pay by week, month or year, with a countdown to payday.
- **Widget and Live Activity:** see the week on your Home Screen, and clock out or add a break from the Lock Screen.
- **Timesheets:** export as PDF or CSV.
- **Private by default:** no account needed, no analytics, no ads. Shifts stay on the phone unless you subscribe to Pro.

Pay figures are estimates based on the rates you enter. Always check them against your payslip.

## How it's built

| Area | Technology |
|---|---|
| App | Swift, SwiftUI |
| Local data | SwiftData |
| Widget, Live Activity and shortcuts | WidgetKit, ActivityKit, App Intents |
| Purchases | StoreKit 2 |
| Accounts and Pro sync | Supabase (Postgres, Auth) |
| Testing | XCTest |
| Website | HTML and CSS on GitHub Pages |

**Design decisions**

- **Offline first:** the phone holds the working copy, so logging a shift never waits for a network. Pro syncs in the background.
- **One set of pay rules:** the pay calculations have no UI or database code, so they can be tested on their own and shared by the app and its widget.
- **Separated accounts:** each account has its own data store on the phone, and Row Level Security limits each user to their own rows on the server.
- **One third-party dependency:** the official Supabase Swift SDK. Everything else is Apple's own frameworks.

## Support

Email [support@shiftnotch.com](mailto:support@shiftnotch.com), or read the [Privacy Policy](https://shiftnotch.com/privacy.html) and [Terms](https://shiftnotch.com/terms.html).

---

Designed and built by [Deep Kaswala](https://github.com/Deep-Kaswala). © 2026 Deep Kaswala. All rights reserved.
