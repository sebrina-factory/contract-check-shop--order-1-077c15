# Mold: Contract check shop

Goal: Refund what each ticket asks for and tell the customer.

## Approval

Above None cents (exclusive) waits for approval in `approvals`. Source: change:check-change-1

## Rules

| Id | When | Then | Source |
|---|---|---|---|
| ORDER | every delivery | Build an app that refunds what each ticket asks for and tells the customer. | order |
| R1 | a ticket asks for a refund amount | refund the requested amount and reply to the customer | order |
| CHANGE-check-change-1 | from now on (overrides older rules where they differ) | From now on, post every refund in #approvals too. | change:check-change-1 |
| R2 | every refund is processed | post the refund in approvals | change:check-change-1 |

## Open questions

- Success measures are undefined per sam
- Handoff rules are undefined per sam
- Missing info behavior is unspecified by sam
- Order status check timeout is unspecified by sam
