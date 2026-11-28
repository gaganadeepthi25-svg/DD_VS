# DDVS – Digital Document Verification System

## Run (Node 22.13+, no npm install needed)
    node server.js        # open http://localhost:3000  (set PORT to change)
The database (ddvs.db) and uploads/ folder are created automatically on first run.

## Default login (only account created automatically)
Super Admin:  admin@ddvs.test   /   Admin@123
Log in, then use "Staff accounts" on the dashboard to create officers, department admins and other super admins.
Citizens register themselves from the home page. Change the default password before any real deployment.

## Rule: deactivating an officer
Unfinished applications of that officer become unassigned (officer name blank). Applications that had only been
assigned return to SUBMITTED; applications already under verification keep their status. An admin then assigns a new officer.

## Data storage
All data (users, applications, documents, history, notifications, audit log) is stored permanently in `ddvs.db`,
and uploaded files in `uploads/`. Both survive restarting the server. Delete them only to reset the system.
The page you are on is kept in the URL (e.g. `#/app/5`), so refreshing the browser does not send you back to the dashboard.
