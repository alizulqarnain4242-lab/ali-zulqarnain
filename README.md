# UniSphere — University Management System

A responsive front-end prototype for a University Management System (UMS), created for a university software engineering project.

## Modules
- Login and account registration (browser-local demonstration only)
- Role-based Admin and Student navigation
- Dashboard summary
- Student records (add, edit, delete, search)
- Course records (add, edit, delete, search)
- Attendance records (add, edit, delete, search)
- Results records (add, edit, delete, search)
- Registered account list for Admin

## Run locally
Open `index.html` in a modern browser. No build step is required.

## Publish with GitHub Pages
1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/(root)`, then Save.
4. Wait for GitHub Pages to publish. The public URL will appear in that Pages section.

## Important limitations
This is a learning/demo prototype. It uses browser `localStorage`, not a real server database. Passwords are not securely hashed and data is only available in the browser where it was entered. Do not use real credentials or sensitive student records. It does not currently provide Gmail/Google OAuth or a production backend. A secure deployment requires a configured backend (for example Supabase), database policies, and OAuth credentials stored as deployment secrets.

## Project
University Management System — University of South Asia, Lahore.
