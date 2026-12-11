# 03 – Rules and fake data for each screen

All data is fake and hard-coded. There is no backend, database or real authentication.

## Shared details

- **Phone route** (shown wherever the customer can't continue online): "Call us on 0800 000 0000, Monday to Friday, 8am to 8pm."
- **Footer on screens 5 to 8:** a small, muted demo link, "Simulate 15 minutes of inactivity", which goes to screen 11.
- **No screen before 5 shows any account details** (name, balance or status).

## Fake login (screen 2)

A simple form with "User ID" and "Password" fields and a "Sign in" button. A few lines of plain JavaScript check the details against three hard-coded test users. There are no real accounts or storage.

| Test user | User ID | Password | Situation | Goes to |
| --- | --- | --- | --- | --- |
| 1 | `alex.morgan` | `demo` | Verified and eligible | Screen 5, Account summary |
| 2 | `sam.patel` | `demo` | Verified but not eligible (risk-flagged) | Screen 4, Can't continue online |
| 3 | `jo.reid` | `demo` | Fails verification | Screen 3, Unable to verify |

- **Any other user ID or password** also goes to screen 3.
- **Test user list:** show it in a small "Test users for this demo" box below the form, so stakeholders can try each one. Style it so it clearly isn't part of the real design, for example with a dashed border.

## Screen rules and data

**1. Landing page**
- Says what the portal is for: see what you owe and set up a payment plan.
- Says identity is confirmed before any account details are shown.
- Shows the phone route for anyone who can't or doesn't want to use the portal.

**2. Identity verification**
- Uses the fake login above.
- Note on screen: "You'll sign in with your usual Legacy Trust online banking details."

**3. Unable to verify**
- Message: "We couldn't confirm your identity, so you can't continue online." Then the phone route.
- Never says which detail was wrong.
- No account details.
- "Try again" goes back to 2.

**4. Can't continue online**
- Message: "We can't help with your account online. Please call us and we'll help you." Then the phone route.
- Never says why.
- No account details.
- No "try again".
- Doesn't say anyone will call.

**5. Account summary** (test user 1, Alex Morgan)
- Total balance: £2,340.00
- Overdue amount: £420.00
- "Figures as of 10 December 2026, 09:14"
- Last contact: 18 November 2026, by phone. "We discussed your balance and you asked about your options."
- Amounts always shown in pounds and pence.

**6. Choose next action**
- Exactly two options: "Choose a payment plan" or "Speak to someone".
- Speaking to someone needs no reason.

**7. Choose a payment plan**

Show three example standard plans, labelled "Example plans. Final plan rules to be confirmed by finance."

| Plan | Per payment | Payments | First payment | Total to repay |
| --- | --- | --- | --- | --- |
| A | £390.00 | 6 monthly | 5 January 2027 | £2,340.00 |
| B | £195.00 | 12 monthly | 5 January 2027 | £2,340.00 |
| C | £130.00 | 18 monthly | 5 January 2027 | £2,340.00 |

- Also include "None of these work for me", which goes to 10.
- For the prototype, selecting any plan goes to screen 8 showing Plan B.

**8. Confirm your plan**
- Shows the full Plan B details.
- Customer must press "Confirm this plan". Nothing is recorded before that.
- Includes "Back" and "Speak to someone".
- Note: "Choosing a plan is not a payment. You'll pay through your usual payment methods."

**9. Confirmation**
- Reference: SR-10293
- "Recorded 10 December 2026, 09:21"
- Plan B details.
- First payment of £195.00 due 5 January 2027, by direct debit, bank transfer or phone.
- "We've sent a confirmation to a••••@example.com."
- The email does not include the account number or the full balance.

**10. A person will contact you**
- Message: "Thanks. One of our team will call you on the number we hold for you."
- Also shows the phone route, in case the customer would rather ring now.
- Ends the self-service journey.

**11. Session ended**
- Message: "For your security, we've signed you out after 15 minutes without activity."
- No account details.
- "Sign in again" goes to 2.

**Optional rep hand-off view**
- Case marked "Handed off".
- Reason: "Asked to speak to someone".
- Timestamped steps the customer took:
  - Signed in, 09:15
  - Viewed summary, 09:16
  - Viewed plans, 09:18
  - Asked to speak to someone, 09:19
