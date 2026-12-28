# LINE Expense Tracking Bot

**English** | [中文](README_zh.md)

An expense tracker that lives inside LINE (input is currently in Chinese; examples below are shown with English translations): record, query and edit expenses with a single sentence. It supports multiple users and family totals, 26 currencies and a travel mode, pushes monthly and annual reports automatically, and includes a web dashboard that opens inside LINE.

I built this for myself and my family to replace our Google Sheets expense log. It was developed with [Claude Code](https://claude.com/claude-code) as a coding partner: I decided the requirements, category rules, permission design and trade-offs, and tested and accepted every feature on my phone; the AI helped write the code and tests.

| Monthly report push (test data) | Annual report push (test data) |
|---|---|
| <img src="images/monthly-report.png" width="360"> | <img src="images/annual-report.png" width="360"> |

| Record in one sentence: saved only after confirmation | Edit in one sentence: shows before and after |
|---|---|
| <img src="images/line-record.jpg" width="360"> | <img src="images/line-modify.jpg" width="360"> |
| **Open a report in one sentence** | **Dashboard details page** |
| <img src="images/line-report.jpg" width="360"> | <img src="images/line-details.jpg" width="360"> |

## Features

- **Record in one sentence**: `昨天跟朋友吃拉麵 1200 日圓` ("Ramen with friends yesterday, 1200 yen") → the LLM extracts the date, item, amount and currency, and pre-fills the category and payment method from the user's own history. A confirmation screen lets the user edit any field; nothing is saved until they confirm.
- **Query in one sentence**: `上個月外食花多少` ("How much did I spend eating out last month?"), `今年花最多的三個分類` ("My top three categories this year"), `這個月比上個月多花多少` ("How much more did I spend this month than last month?"), `在日本花了多少` ("How much did I spend in Japan?") → returns a summary, ranking or comparison; for itemized records it adds a "View details on the web" card that opens the dashboard details page.
- **Edit in one sentence**: `剛剛那筆改成 150` ("Change that last one to 150"), `刪掉昨天的咖啡` ("Delete yesterday's coffee") → shows the record before and after, and saves only after confirmation.
- **Automated reports**: a monthly report on the 5th of each month and an annual report each January (text + matplotlib charts), one for each person and one for the family total.
- **Year-over-year comparison** (from the 2027 annual report): income, expenses and each variable-expense category are compared with last year. A year still in progress is compared only up to the same date last year, and if last year's records start mid-year, both years count only the months that have data.
- **Web dashboard**: a LINE LIFF page for any month or year, with charts drawn in Chart.js.
- **Details page**: every transaction in one place, filterable by period, income or expense, and category, plus item keyword, payment method and currency. Totals use the same rules as the reports. Tap a record to edit or delete it. Tapping a category in a monthly or annual report opens its details directly, and the list loads the next page automatically on scroll.
- **Personal balance sheet**: an assets tab that only the owner can see. Add accounts (cash and savings, time deposits, investments, savings insurance, other assets, liabilities), each in its own currency, and fill in the numbers once a month. For investments, enter shares and total invested; month-end prices are filled in automatically when available. It shows net worth, its breakdown and trend, and investment returns.
- **Custom categories**: start from the default categories, then add, rename, reorder or deactivate them, and set each one's type, emoji, color and the description given to the LLM. LINE buttons, one-sentence input, reports and the dashboard all follow the user's own categories. Family members share one set so that family totals add up.
- **Wish list**: users report bugs or request features from the dashboard. Everyone can see each other's wishes and their progress (but not who posted them); the admin sets the status, replies, and can notify the poster via LINE.
- **Multi-currency and travel mode**: `旅遊 巴黎` ("Travel Paris") switches the time zone and default currency in one step. Each person's reports are calculated in their own home currency; other currencies are listed separately with an exchange-rate reference value.
- **Admin-approved sign-up**: new users need admin approval after adding the bot as a friend; access can be suspended and restored.

## Design Highlights

**The LLM only *understands*; it never *executes***
The LLM only outputs a structured query plan (period, category, scope, currency). Code validates the plan before querying the database; the LLM never writes SQL. Query scope (the user only, or their family members) is decided by the backend from the user's identity, never taken from the LLM's output. Every record or edit made in LINE requires the user to confirm, and on confirmation the record is re-read to check its owner and deletion status again. On the details page, edits are saved only when the user taps Save, deletions need a second confirmation, and every write is limited to the user's own, non-deleted records.

**All amounts are calculated in code**
Category rules (income, investment, fixed, variable) live in one place and are shared by the pushed reports, the dashboard and natural-language queries. The reply to the `本月` ("This month") command and to the question "How much did I spend this month?" come from the same code, and tests ensure the two are identical.

**Multiple currencies and exchange rates**
Each person's reports are calculated in their own home currency. For closed periods, exchange rates are frozen in `fx_snapshots`; open periods use live rates. Reference values for past months therefore don't change each time they are viewed.

**Security and privacy**
- Every dashboard API call verifies the LIFF access token and checks that the token was issued for this service's channel.
- Row Level Security is enabled on every Supabase table.
- Cron routes are protected by a secret that is accepted only in a header and compared in constant time.
- One-sentence input has a length limit, and LLM usage is rate-limited per user (per 10 minutes and per 24 hours) so the quota can't be exhausted.
- The dashboard sends security headers (for example, it can't be embedded in an iframe), and the external Chart.js script is loaded with SRI.
- Report images are stored in a private bucket and pushed using signed URLs.
- Deletion is soft deletion; keys live only in environment variables.

**Testability**
Parsing, dates and time zones, currencies, aggregation, report text and permission scope are all pure functions that don't depend on LINE or the database. Flow tests use fake database, LINE and LLM clients. 35 test files with more than 1,400 checks run automatically on every push via GitHub Actions.

## Architecture

```
LINE Messaging API ──▶ Flask webhook (Render, gunicorn)
                         ├─ Commands / one-sentence record, query, edit
                         │     └─ LLM (Gemini, switchable to Claude) → structured output → validated in code
                         ├─ /cron/monthly, /cron/annual ◀── cron-job.org
                         │     └─ Aggregate → matplotlib charts → Supabase Storage (private) → LINE push
                         └─ /dashboard, /api/* ◀── LIFF web dashboard (Chart.js)
                                   │
                         Supabase (Postgres) + exchange-rate API (open.er-api.com)
```

The webhook only dispatches events; recording, editing, queries, accounts and admin features each live in their own module under `handlers/`.

**Tech stack**: Python 3.13, Flask, gunicorn, LINE Messaging API / LIFF, Supabase (Postgres, Storage), Gemini / Claude API, matplotlib, Chart.js, GitHub Actions, Render

## Roadmap

- **Trip reports**: define a trip by date range and currency to see how much the whole trip cost and which categories it went to; works for domestic trips too.
- **CSV export from the details page**: export the records matching the current filters through a time-limited download link opened in an external browser (downloads in LINE's in-app browser are unreliable).

## Source Code

The source code for this project is not public; this repository only presents the project overview and screenshots. If you'd like to review the code or see a live demo, feel free to contact me through GitHub.

© 2026 Kai-Wen Huang. All rights reserved.
