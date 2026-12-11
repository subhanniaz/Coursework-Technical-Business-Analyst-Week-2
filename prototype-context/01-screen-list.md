# 01 – Screen list and how the screens connect

Smart-Recovery portal, Phase 1. Based on the Task 1 screen list, with one change: "not eligible" now has its own screen (4), so screen 10 is only for customers who ask to speak to someone. This matches the backlog, where an ineligible customer is sent to the phone route and nobody calls them (KAN-25), but a customer who asks to speak to someone gets a call (KAN-34).

## Screens

| # | File | Screen | Connects to |
| --- | --- | --- | --- |
| 1 | `index.html` | Landing page | "Continue" → 2. Phone route shown for anyone who doesn't want to use the portal. |
| 2 | `sign-in.html` | Identity verification (fake login) | Test user 1 → 5. Test user 2 → 4. Test user 3, or any wrong details → 3. |
| 3 | `unable-to-verify.html` | Unable to verify (exception) | "Try again" → 2. Otherwise the phone route. |
| 4 | `not-eligible.html` | Can't continue online (exception) | Phone route only. End. |
| 5 | `account-summary.html` | Account summary and interaction history | "Continue" → 6. Shows the full interaction history, including any promise to pay a representative recorded (recorded only, not created in portal). |
| 6 | `next-action.html` | Choose next action | "Choose a payment plan" → 7. "Speak to someone" → 10. |
| 7 | `choose-plan.html` | Choose a payment plan | Select a plan → 8. "Back" → 6. "None of these work for me" → 10. |
| 8 | `confirm-plan.html` | Confirm your plan | "Confirm" → 9. "Back" → 7. "Speak to someone" → 10. |
| 9 | `confirmation.html` | Confirmation and next steps | "Finish" → 1. End of main path. |
| 10 | `speak-to-someone.html` | A person will contact you (exception) | "Finish" → 1. End. |
| 11 | `session-ended.html` | Session ended (exception) | "Sign in again" → 2. |
| 11b | `rep-handoff.html` | Optional: rep hand-off view | Not part of the customer journey. Opened from the handed-off case on screen 13. Build last, only if time allows. Not built yet. |
| 12 | `rep-login.html` | Representative sign in (fake login) | `rep.ellis` / `demo` → 13. Any other details stay on 12 with one generic message. Not part of the customer journey. |
| 13 | `rep-dashboard.html` | Representative dashboard ("My cases") | Lists only the signed-in rep's own cases. The handed-off case opens 11b once it is built. Not part of the customer journey. |

## Paths

- **Main path:** 1 → 2 → 5 → 6 → 7 → 8 → 9
- **Exception: failed verification:** 1 → 2 → 3 → (try again) 2
- **Exception: not eligible:** 1 → 2 → 4
- **Exception: speak to someone:** 6, 7 or 8 → 10
- **Exception: session ended:** any screen from 5 to 8 → 11, using a small "Simulate 15 minutes of inactivity" demo link in the footer
- **Representative path (not customer-facing):** 12 → 13 (→ 11b if built)
- **Promise to pay, full routing:** customer has a phone call with a representative → the representative records the promise to pay on `rep-dashboard.html` (13) → it appears in the customer's interaction history on screen 5. The customer-facing part is **recorded only, not created in portal (out of Phase 1).** There is no promise-to-pay button, form or screen for the customer.

## Not shown as a screen

- **Eligibility check:** runs between 2 and 5. The customer never sees it, and never sees why they were found not eligible.
- **Promise-to-pay:** not something the customer can create in Phase 1, so the plan flow covers standard payment plans only. It appears only as a recorded outcome in the interaction history on screen 5 (see "Promise to pay, full routing" above).
- **Payment:** not taken in the portal. Screen 9 explains how to pay through the existing routes.
