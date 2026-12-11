# Smart-Recovery portal prototype (Phase 1)

A clickable, plain HTML and CSS prototype of the Legacy Trust Smart-Recovery self-service portal. All data is fake and hard-coded. There is no backend, database or real authentication.

Open `index.html` in a browser to start.

## How it is built

- One HTML file per screen, one shared stylesheet (`styles.css`).
- JavaScript is used only for the fake logins: `sign-in.html` (customers) and `rep-login.html` (representatives). Nothing is stored, so later screens can also be opened directly by URL.
- Each screen has the same annotation below as an HTML comment just inside its `<body>`. Annotations are not visible on the page.
- The only visible demo aids are the "Test users for this demo" box on screen 2 and the "Simulate 15 minutes of inactivity" footer link on screens 5 to 8.

## Test users (screen 2)

| User ID | Password | Situation | Goes to |
| --- | --- | --- | --- |
| `alex.morgan` | `demo` | Verified and eligible | Screen 5, account summary |
| `sam.patel` | `demo` | Verified but not eligible | Screen 4, can't continue online |
| `jo.reid` | `demo` | Fails verification | Screen 3, unable to verify |

Any other user ID or password also goes to screen 3. The prototype never says which detail was wrong.

## Test representative (screen 12)

| Rep ID | Password | Goes to |
| --- | --- | --- |
| `rep.ellis` | `demo` | Screen 13, rep dashboard ("My cases") |

Any other Rep ID or password stays on screen 12 and shows one generic message, never saying which detail was wrong. The representative screens (12 and 13) are not linked from the customer journey: open `rep-login.html` directly.

## Promise to pay: full routing

1. The customer has a phone call with a representative.
2. The representative records the promise to pay on `rep-dashboard.html` (screen 13).
3. It appears in the customer's interaction history on screen 5 (`account-summary.html`).

The customer-facing part is **recorded only, not created in portal (out of Phase 1).** There is no promise-to-pay button, form or screen for the customer.

## Screen annotations

### Screen 1: Landing page (`index.html`)

- **Story IDs:** KAN-15, KAN-23
- **Key data shown:** What the portal is for (see what you owe, set up a payment plan); statement that identity is confirmed before any account details are shown; phone route. No account details.
- **Validation or business rule:** No account details are shown before identity is confirmed. Anyone who can't or doesn't want to use the portal is shown the phone route.
- **Next step:** "Continue" goes to screen 2 (sign-in).
- **Branch outcome:** Customers who don't want to use the portal use the phone route shown on this screen.

### Screen 2: Identity verification (`sign-in.html`)

- **Story IDs:** KAN-16, KAN-17
- **Key data shown:** User ID and Password fields, "Sign in" button, note about using usual online banking details. Demo-only box listing the three test users. No account details.
- **Validation or business rule:** Form validation: User ID and Password are both required, and the form can't be submitted while either is empty. Details that don't match a test user go to screen 3 (unable to verify). Business rules: fake login checks hard-coded test users in a few lines of JavaScript, with no real authentication and nothing stored. Never say which login detail was wrong. Eligibility is checked after verification and before any account details are shown, and the customer never sees why they were found not eligible.
- **Next step:** Test user 1 (alex.morgan / demo) is verified and eligible, so goes to screen 5 (account summary).
- **Branch outcome:** Test user 2 (sam.patel / demo) is verified but not eligible, so goes to screen 4. Test user 3 (jo.reid / demo) or any other details go to screen 3.

### Screen 3: Unable to verify (`unable-to-verify.html`)

- **Story IDs:** KAN-24, KAN-22, KAN-23
- **Key data shown:** Message that identity couldn't be confirmed; phone route. No account details.
- **Validation or business rule:** Never say which detail was wrong. Failed attempt is recorded with a timestamp and a summary is attached to the case. No rep task or call is created.
- **Next step:** "Try again" returns to screen 2 (sign-in).
- **Branch outcome:** After a limited number of failed attempts, phone route only. The customer stays on the phone route.

### Screen 4: Can't continue online (`not-eligible.html`)

- **Story IDs:** KAN-25, KAN-17, KAN-22, KAN-23
- **Key data shown:** Message that we can't help with the account online; phone route. No account details.
- **Validation or business rule:** Never tell the customer why they were found not eligible. No "try again". Does not say anyone will call, and no call is created: the customer is sent to the phone route only. A hand-off summary is attached to the case.
- **Next step:** None. The customer uses the phone route. End of the path.
- **Branch outcome:** None. This screen has no other links or buttons.

### Screen 5: Account summary (`account-summary.html`)

- **Story IDs:** KAN-29, KAN-30, KAN-14, KAN-21
- **Key data shown:** Alex Morgan. Total balance £2,340.00; overdue amount £420.00; "Figures as of 10 December 2026, 09:14". Full interaction history, newest first (7 entries). Each entry shows date and time, channel (phone, online or letter), handled by (team member or "Customer, online"), outcome, and promise to pay or "Not recorded". The most recent entry is 18 November 2026, by phone: "We discussed your balance and you asked about your options." One earlier phone entry (29 October 2026) shows a promise to pay recorded by a representative: £390.00 on 5 January 2027, no online action.
- **Validation or business rule:** First screen that may show account details, and only after verification and the eligibility check, so the history is only ever shown for the verified, eligible customer (alex.morgan). sam.patel and jo.reid never reach this screen. Amounts are always shown in pounds and pence. History is read from the existing record and all entries are dated before 10 December 2026. Promise to pay is a recorded outcome only: it is recorded by a representative from a phone call on rep-dashboard.html (screen 13) and appears here. It is not created in the portal, so there is no button, form or screen for it (out of Phase 1). A promise to pay is kept separate from the plan and payment statuses.
- **Next step:** "Continue" goes to screen 6 (choose next action).
- **Branch outcome:** Footer demo link "Simulate 15 minutes of inactivity" goes to screen 11 (session ended).

### Screen 6: Choose next action (`next-action.html`)

- **Story IDs:** KAN-30, KAN-34
- **Key data shown:** Exactly two options: "Choose a payment plan" and "Speak to someone". Note that no reason is needed to speak to someone.
- **Validation or business rule:** Only two options are offered. Speaking to someone needs no reason.
- **Next step:** "Choose a payment plan" goes to screen 7 (choose a payment plan).
- **Branch outcome:** "Speak to someone" goes to screen 10 (a person will contact you). Footer demo link "Simulate 15 minutes of inactivity" goes to screen 11.

### Screen 7: Choose a payment plan (`choose-plan.html`)

- **Story IDs:** KAN-31, KAN-34
- **Key data shown:** Three example standard plans (A: £390.00 x 6 monthly; B: £195.00 x 12 monthly; C: £130.00 x 18 monthly), each with first payment 5 January 2027 and total to repay £2,340.00. Labelled "Example plans. Final plan rules to be confirmed by finance."
- **Validation or business rule:** Only standard payment plans are shown (no promise-to-pay in Phase 1). Plan details are examples until finance confirms the final rules. For the prototype, selecting any plan goes to screen 8 showing Plan B.
- **Next step:** Selecting a plan goes to screen 8 (confirm your plan).
- **Branch outcome:** "Back" goes to screen 6. "None of these work for me" goes to screen 10. Footer demo link "Simulate 15 minutes of inactivity" goes to screen 11.

### Screen 8: Confirm your plan (`confirm-plan.html`)

- **Story IDs:** KAN-32, KAN-21
- **Key data shown:** Full Plan B details (£195.00 x 12 monthly, first payment 5 January 2027, total to repay £2,340.00). Note: "Choosing a plan is not a payment. You'll pay through your usual payment methods."
- **Validation or business rule:** Nothing is recorded until the customer presses "Confirm this plan". Plan status and payment status are kept separate: choosing a plan is not a payment.
- **Next step:** "Confirm this plan" goes to screen 9 (confirmation).
- **Branch outcome:** "Back" goes to screen 7. "Speak to someone" goes to screen 10. Footer demo link "Simulate 15 minutes of inactivity" goes to screen 11.

### Screen 9: Confirmation and next steps (`confirmation.html`)

- **Story IDs:** KAN-33, KAN-13
- **Key data shown:** Reference SR-10293; "Recorded 10 December 2026, 09:21"; Plan B details; first payment of £195.00 due 5 January 2027 by direct debit, bank transfer or phone; confirmation sent to a••••@example.com.
- **Validation or business rule:** The plan is recorded only after the customer confirmed it, and the action is recorded in the case record. No payment is taken in the portal. The confirmation email does not include the account number or the full balance.
- **Next step:** "Finish" goes to screen 1 (landing page). End of the main path.
- **Branch outcome:** None. This screen has no other choices.

### Screen 10: A person will contact you (`speak-to-someone.html`)

- **Story IDs:** KAN-34, KAN-22
- **Key data shown:** Message that one of the team will call on the number we hold; phone route in case the customer would rather ring now.
- **Validation or business rule:** Asking to speak to someone needs no reason. A hand-off summary is created and a call is arranged. This ends the self-service journey.
- **Next step:** "Finish" goes to screen 1 (landing page). End of the path.
- **Branch outcome:** None. The customer can also use the phone route shown on this screen.

### Screen 11: Session ended (`session-ended.html`)

- **Story IDs:** KAN-18, KAN-35
- **Key data shown:** Message that the customer was signed out after 15 minutes without activity. No account details.
- **Validation or business rule:** The session ends after 15 minutes of inactivity to keep account details safe. The abandoned session is recorded. No account details are shown.
- **Next step:** "Sign in again" goes to screen 2 (sign-in).
- **Branch outcome:** None. Reached from screens 5 to 8 via the footer demo link "Simulate 15 minutes of inactivity".

### Screen 12: Representative sign in (`rep-login.html`)

- **Story IDs:** KAN-26, KAN-21
- **Key data shown:** Rep ID and Password fields, "Sign in" button. One generic error message after a failed attempt. No case or customer details.
- **Validation or business rule:** Form validation: Rep ID and Password are both required, and the form can't be submitted while either is empty. Business rules: fake login checks one hard-coded test rep (rep.ellis / demo) in a few lines of JavaScript, with no real authentication and nothing stored. A wrong Rep ID or password shows the same generic message, and never says which detail was wrong. This is the same pattern as the customer fake login on screen 2.
- **Next step:** rep.ellis with password demo goes to screen 13 (rep-dashboard.html).
- **Branch outcome:** Any other details stay on this screen and show the generic message "We couldn't sign you in. Check your details and try again."

### Screen 13: Representative dashboard, My cases (`rep-dashboard.html`)

- **Story IDs:** KAN-26, KAN-21, KAN-30
- **Key data shown:** One list headed "My cases" with the three cases that rep.ellis is entitled to view (CASE-4101 Alex Morgan, CASE-4102 Dana Whitfield, CASE-4103 Marcus Bell). Each row shows case reference, customer name, status, last action, days open and promise to pay status. Status shows the plan status and payment status separately. Promise to pay shows "Captured by rep on call, [date], £[amount] by [date]" or "Not captured". CASE-4103 is marked "Handed off". Line under the table: promise to pay is recorded manually by the rep from a phone call and is not created in the portal. No balances or other full account details.
- **Validation or business rule:** A rep only sees their own cases, and there is no way to open a case that belongs to another rep. Only the fields a rep needs are shown, not full account details. Plan status and payment status are separate. Promise to pay is recorded manually by the rep from a phone call and not created in the portal (out of Phase 1). Once recorded here it appears in the customer's interaction history on screen 5 (case CASE-4101 matches the 29 October 2026 entry for Alex Morgan).
- **Next step:** When rep-handoff.html (screen 11b, optional) is built, the handed-off case (CASE-4103) opens it. It has not been built yet, so the case reference is not a link.
- **Branch outcome:** No other links or buttons on this screen. Reached from screen 12 after a successful rep sign in.
