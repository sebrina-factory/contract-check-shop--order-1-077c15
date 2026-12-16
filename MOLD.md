# Mold: Contract check shop

Goal: Refund what each ticket asks for and tell the customer.

## Rules

| Id | When | Then | Source |
|---|---|---|---|
| ORDER | every delivery | Build an app that refunds what each ticket asks for and tells the customer. | order |
| R1 | a ticket asks for a refund amount | refund the requested amount and reply to the customer | order |

## Open questions

- Success measures are undefined per sam
- Handoff rules are undefined per sam
- Missing info behavior is unspecified by sam
- Order status check timeout is unspecified by sam
