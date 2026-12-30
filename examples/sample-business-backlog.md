# Sample Business Backlog

> The following is a fictional example for testing the prompt. The figures are illustrative and do not represent a real company.

## Company context

- **Company:** Northstar Office Supplies
- **Industry:** B2B office supplies
- **Current situation:** The company wants to improve cash flow, reduce order-processing delays, and strengthen customer retention.
- **Planning period:** Two weeks
- **Available capacity:** 40 team-hours
- **Resource constraints:** One operations coordinator and one sales representative are available part-time.

## Initiatives

| ID | Title | Description | Estimated effort | Business area | Deadline | Dependency |
|---|---|---|---:|---|---|---|
| B01 | Review overdue invoices | Identify overdue customer invoices and prepare a follow-up process. | 8 hours | Finance | This week | None |
| B02 | Improve order handoff | Document the handoff between sales and operations to reduce processing delays. | 12 hours | Operations | No confirmed date | None |
| B03 | Create customer feedback survey | Collect feedback from existing customers about service quality. | 6 hours | Customer Service | This month | None |
| B04 | Launch referral campaign | Prepare a referral offer for existing customers. | 10 hours | Sales and Marketing | Next month | B03 |
| B05 | Update supplier records | Review missing contact and payment details in supplier records. | Not estimated | Operations | No confirmed date | None |
| B06 | Investigate recurring billing errors | Determine why some invoices contain incorrect item quantities. | 8 hours | Finance | This week | None |

## Testing note

The agent should preserve the estimates, identify B05 as needing clarification, respect the dependency between B03 and B04, and keep the selected workload within the 40-hour capacity.
