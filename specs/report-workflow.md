# Lucerne Publishing reporting instructions

## Purpose

The report shows each customer net sales for September 2026, sales minus returns, in US cents.

## Audience

Finance team and account managers use it in the month-end review to follow up accounts.

## Inputs
The data/customer-accounts.csv file contains account IDs, types and regions.
The data/sales-transactions.csv contains transaction IDs, account IDs, dates and amounts in cents.

## Outputs

The customer account report is reports/customer-account-report.csv with every customer, counts and net sales.
The exceptions report is reports/exceptions.csv with entries whose customer is unknown.

## Scope

September 2026 in US dollars held as cents; August and October are excluded.

## Human approval

The business analyst must check and approve the report before the pull request is merged.

------------------------------

## How to prepare the report

**Reporting period**: TODO: Explain which dates belong in this report.

**Sales and returns**: TODO: Explain amounts in cents and how to handle returns.

**Customers**: TODO: Explain how to match customers and include those with no activity.

**Repeated entries**: TODO: Explain when an entry is counted once and when to stop.

## Unmatched customers

**Unmatched entries**: TODO: Explain what to do when a customer cannot be found.

## When to stop

**Problems with the files**: TODO: Explain which problems must stop the work rather than be guessed at.

------------------------------

## Expected results

Enter whole numbers in cents, without dollar signs or commas.

| Account ID | Entry count | Net sales in cents |
|------------|-------------|--------------------|
| A100       | TODO        | TODO               |
| A200       | TODO        | TODO               |



| Check                 | Expected amount in cents |
|-----------------------|--------------------------|
| Known customers       | TODO                     |
| Unmatched customers   | TODO                     |
| All September entries | TODO                     |
