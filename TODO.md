# Trip Planner App Fixes and Authentication Integration

## Tasks Completed
- [x] Create .env file with required environment variables
- [x] Fix app.js: Add passport require, session middleware, passport.initialize, and use authRoutes
- [x] Remove or ignore routes/todoRoutes (routes/plan.js already exists and is correct)
- [x] Add ensureAuth middleware to protected routes in plan.js
- [x] Install dependencies and test the app functionality

## Summary of Changes
- Created .env file with MongoDB URI and OAuth credentials placeholders.
- Updated app.js to include Passport, session middleware, and authRoutes.
- Added ensureAuth middleware to protected routes in routes/plan.js (create, edit, delete).
- The app now runs successfully on port 3000, connected to MongoDB.
- Authentication is integrated using Passport with Google and GitHub OAuth.
- Public routes (home page) are accessible without login, protected routes require authentication.
- Views include basic authentication checks (e.g., in index.ejs for creating lists).

## Next Steps
- Set up actual OAuth credentials in .env for Google and GitHub.
- Test authentication flow by logging in and accessing protected routes.
- Customize views further if needed for better UX.
