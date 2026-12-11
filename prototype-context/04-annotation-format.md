# 04 – Annotation format

Every screen gets one annotation in two places:

1. **An HTML comment** at the top of the screen's file, just inside `<body>`.
2. **An entry in `prototype/README.md`**, under a heading for that screen.

Keep annotations out of the visible page. The prototype should look like the customer would see it. The only visible demo aids are:
- The test-user box on screen 2.
- The inactivity link in the footer of screens 5 to 8.

## Fields (all five are required)

- **Story IDs:** keys from `02-story-map.md` only
- **Key data shown:** what the customer sees on this screen
- **Rule:** the business rule this screen follows
- **Next step:** where the main action goes
- **Branch outcome:** where the other choices or failures go

## Worked example (screen 3)

```html
<!--
  Screen 3: Unable to verify (exception)
  Story IDs: KAN-24, KAN-22, KAN-23
  Key data shown: Message that identity couldn't be confirmed; phone route. No account details.
  Rule: Never say which detail was wrong. Failed attempt is recorded with a timestamp and a summary is attached to the case. No rep task or call is created.
  Next step: "Try again" returns to screen 2 (sign-in).
  Branch outcome: After a limited number of failed attempts, phone route only. The customer stays on the phone route.
-->
```

The README entry repeats the same five fields as a short list under `### Screen 3: Unable to verify`.
