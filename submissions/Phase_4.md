# Phase 1 screen list: Smart-Recovery portal

Ten customer screens and one representative view. The customer screens follow the To-Be map, and the exception screens show where each branch ends.

## Screens and how they connect

| Screen | Connects to |
| --- | --- |
| 1. Landing page (what the portal is for, identity confirmed first) | Continue to 2 |
| 2. Identity verification (the bank's existing sign-in) | Verified: eligibility check (not shown), then 4 or 9. Failed or service unavailable: 3 |
| 3. Unable to verify (cannot continue online, phone route shown) | Try again to 2 (limited attempts), or the phone route |
| 4. Account summary (balance, overdue amount, last contact) | Continue to 5 |
| 5. Choose next action (choose a plan, or speak to someone) | Plan to 6. Speak to someone to 9 |
| 6. Choose a payment plan (standard plans) | Select to 7. Back to 5. No plan fits or speak to someone to 9 |
| 7. Confirm your plan (full details, confirm button) | Confirm to 8. Back to 6. Speak to someone to 9 |
| 8. Confirmation and next steps (reference, first payment, email sent) | Finish (end) |
| 9. Routed to a representative (a person will contact you) | End |
| 10. Session ended (hidden after 15 minutes of inactivity) | Start again at 2 |

**Representative view (not customer-facing).** A handed-off case shows the reason (verification failed, not eligible or asked to speak to someone), what the customer saw and chose, and the last step reached, with timestamps. The case stays marked as handed off until the rep records an outcome. The rep's phone call stays manual.

## Main path

1 Landing page → 2 Identity verification → (eligibility check, not shown) → 4 Account summary → 5 Choose next action → 6 Choose a payment plan → 7 Confirm your plan → 8 Confirmation and next steps

## Exception paths

| Exception | Path |
| --- | --- |
| Failed verification | 2 → 3 → try again (back to 2) or the phone route |
| Not eligible | 2 → (eligibility check) → 9 |
| Asked to speak to someone | 5, 6 or 7 → 9 |
| No standard plan fits | 6 → 9 |
| Customer stops responding | Any screen after 2 → 10 |

