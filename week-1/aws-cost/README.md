# Day 5: AWS Budgets and Cost Explorer

## Create a ₹500 budget alert

1. Open **Billing and Cost Management** → **Budgets** → **Create budget**.
2. Choose **Customize (advanced)** → **Cost budget**.
3. Name: `sasmita-week1-budget`. Period: **Monthly**. Amount: **500** (INR, or the USD equivalent if the account bills in USD).
4. Add alert thresholds:
   - 80% of **actual** cost → email me
   - 100% of **forecasted** cost → email me
5. Create the budget and confirm the email subscription if asked.

Check the account's billing currency first. Budgets use the account's currency.

## Explore Cost Explorer

1. **Billing and Cost Management** → **Cost Explorer**.
2. Set the date range to this month, granularity **Daily**.
3. Group by **Service**, then by **Region**, then by **Tag** (for example `Owner`).
4. Note which services cost the most.

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-12-01,End=2026-12-31 \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE
```

Each Cost Explorer API call costs a small fee, so use the console for exploring.

## Practice log

- [ ] ₹500 budget created with alerts
- [ ] Explored Cost Explorer by service, region and tag
- [ ] Screenshots saved to SharePoint (hide account IDs)

## What I learned / challenges

- 
