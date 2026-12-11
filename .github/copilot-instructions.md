# Copilot instructions: Smart-Recovery portal prototype

This repository holds a clickable prototype of the Legacy Trust Smart-Recovery self-service portal (Phase 1). The design is in `prototype-context/`. Read those files before building or changing anything.

## Always

- Build in plain HTML and CSS, in the `prototype/` folder.
- One HTML file per screen, using the file names in `prototype-context/01-screen-list.md`.
- One shared stylesheet: `prototype/styles.css`.
- Hard-code all data from `prototype-context/03-rules-and-data.md`.
- Use JavaScript only for the fake login on the sign-in screen, and keep it to a few lines.
- Every screen needs an annotation in the format in `prototype-context/04-annotation-format.md`, both as an HTML comment and in `prototype/README.md`.
- Only use story keys listed in `prototype-context/02-story-map.md`.
- Keep annotations out of the visible page.

## Never

- No backend, database, frameworks, build tools or external libraries.
- No real authentication, and no storing of user details.
- No account details on any screen before the account summary.
- Never tell a customer why they were found not eligible, or which login detail was wrong.

## Style

- Simple and readable: focus on structure and flow, not visual polish.
- Clear headings, one main action per screen, and visible "Back" links where the screen list has them.
- Basic accessibility: labelled form fields, real buttons and links, and good contrast.