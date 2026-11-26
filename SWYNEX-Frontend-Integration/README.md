# SWYNEX – TimeCapsule Frontend Integration

A responsive frontend for the TimeCapsule memory-capsule application. This project demonstrates API integration with loading, success, and error states.

## Features
- Login and account registration
- Create a memory capsule with a future unlock date
- Load and refresh the user's capsules
- Loading indicators and user-friendly API error messages
- Responsive blue-and-white interface

## Tech stack
HTML5, CSS3, JavaScript (Fetch API), Node.js/Express backend, MongoDB (backend).

## Run locally
1. Start your Task 2 backend.
2. Open `index.html` with VS Code Live Server (recommended).
3. In `index.html`, set `API_BASE` to your backend URL, including `/api`.
4. Ensure your backend allows requests from the frontend origin through CORS.

Default API base: `http://localhost:5000/api`

## API routes used
- `POST /auth/signup`
- `POST /auth/login`
- `GET /capsules`
- `POST /capsules`

## Expected response notes
The login endpoint should return a JWT as `token` or `accessToken`. Capsule creation expects `title`, `message`, and `unlockAt`. If your Task 2 backend uses different field names or response shapes, update the corresponding request/response mapping in `index.html`.

## Publish to GitHub
Create a public repository named `SWYNEX-Frontend-Integration`, then upload the contents of this folder and commit the changes.

## Important
GitHub Pages can host this static frontend, but it cannot host the Express/MongoDB backend. For a live public demo, deploy the backend separately and change `API_BASE` to its public HTTPS URL.
