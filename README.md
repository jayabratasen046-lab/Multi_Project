# MSH Management

A starter web application for bio laboratory operations.

## Features
- Test record and queue management
- Result entry and verification workflow
- Inventory tracking for reagents and consumables
- Shared patient records are registered once from Registration and searchable by patient name or phone across OPD, IPD, test orders, test records, and results
- IPD admission workflow with administrator controls for admissions, configurable departments, clinical charts, orders/charges, and payments
- OPD workflow for existing patient lookup, UHID and visit IDs, appointments and walk-ins, queue management, assessment, consultation, date-filtered visit history, and doctor review; the Order Diagnostic Tests section lets staff save and edit clinical-only test selections without creating a Test Order or bill, while confirmed orders go unpaid to Test Order for billing; saved clinical sections are activity-logged, including edits after completion, and billed or sample-processed test orders remain locked
- OPD consultation can attach private PDF/image prescription scans and use local OCR to extract only medical observations, tests, and medicines; patient/doctor identity and other non-medical header text are ignored, handwriting must be reviewed, and medicine orders are never submitted automatically
- Simple reporting dashboard

## Run locally

```bash
npm install
npm start
```

Then open http://localhost:3000

## Administrator access

On first run, open http://localhost:3000/admin/login and create the first administrator account. Use a password with at least 12 characters. There is no default admin password. After setup, sign in with that account to access the platform and manage records or add other administrator accounts.

All operational pages and data-changing routes require an active administrator session. Sessions expire after eight hours and are cleared when the server restarts. For deployments, set a private, stable `SESSION_SECRET` and run behind HTTPS; cookies are marked secure when `NODE_ENV=production`.
