# Connect — Social Feed Demo

Responsive social-feed front end built with semantic HTML, CSS and vanilla JavaScript. Independent learning project; not affiliated with any existing social network.

## Features
- Responsive desktop, tablet and mobile layout
- Create and delete local demo posts
- Like/unlike posts and add comments
- Search by author or post text; filter liked posts
- Browser-local persistence with malformed-data recovery
- Accessible labels, keyboard-operable controls and live feed updates
- No external packages, remote APIs, authentication or backend

## Run locally
Open index.html in a modern browser. Posts are stored in that browser's local storage.

## Tests
Requires Node.js 18 or newer:
```bash
npm test
```
Node's built-in test runner covers normalization, malformed records, search, liked filtering, like-count transitions and storage recovery. Responsive layout and browser interactions still need a manual browser check.

## Privacy
Do not enter real credentials or sensitive information. This demo has no server or real user accounts.

## Next milestones
1. Add browser-level interaction tests.
2. Add optional API-backed persistence with authentication and server-side validation.
3. Add pagination and moderation before multi-user functionality.