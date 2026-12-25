# Day 5: AWS Budget Alert Practice Log

What I did, what I saw, and what I learned. Screenshots are in [screenshots/](screenshots/).

- **Account:** TGIX test account
- **Budget:** `sasmita-week1-budget`, monthly, ₹500 (entered as **$5.38**)

Account cost figures and my email address are hidden in the screenshots.

## 1. Budget details

![budget details](screenshots/01-budget-details.png)

**Steps:** Billing and Cost Management → Budgets → Create budget → Customize (advanced) → Cost budget.

| Setting | Value |
|---|---|
| Period | Monthly |
| Renewal type | Recurring budget (renews on the 1st of each month) |
| Start month | Dec 2026 |
| Budgeting method | Fixed |
| Budgeted amount | `5.38` (USD) |
| Scope | All AWS services |

**Challenge: the account is billed in US dollars**

- The amount field showed **($)**, not ₹. AWS Budgets uses the account's billing currency.
- I converted ₹500 to US dollars at the exchange rate on the day and entered **$5.38**.
- If the exchange rate changes a lot, the alert will no longer match ₹500 exactly. The budget amount can be edited at any time.

## 2. Alert threshold

![budget alert](screenshots/02-budget-alert.png)

| Alert | Threshold | Trigger | Notification |
|---|---|---|---|
| 1 | 80% of budgeted amount | Actual | Email to my work address |

**What I learned**

- **Actual** alerts fire when real spend crosses the threshold.
- **Forecasted** alerts fire when AWS predicts the month will cross it, so they warn earlier. A second alert at 100% Forecasted is recommended.
- Alerts are checked about once a day, so an email can arrive up to 24 hours late.

## 3. Budget created

![budget created](screenshots/03-budget-created.png)

**What I saw**

- `sasmita-week1-budget` in the list with **Thresholds: OK**, **Health status: Healthy**, **Billing View: Primary View** and **Budget: $5.38**.
- **Amount used** was empty because no cost had been recorded against it yet.

**What I learned**

- A budget **only sends alerts**. It does not stop or delete resources, so cleanup is still my job.
- Budgets with no actions are free.
- Billing data is updated a few times a day, so new costs take time to appear.
- The budget is **kept** after the lab. It is meant to stay.

## Permissions used

No `AccessDenied` errors. Actions used: `budgets:ViewBudget`, `budgets:ModifyBudget`.
