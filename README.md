# BloodConnect website

A responsive student-project prototype for a blood donor finder.

## Run locally
Open `index.html` in a web browser.

## Publish with GitHub Pages
1. Create a new GitHub repository named `bloodconnect`.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. The URL will appear in the Pages section.

## Important limitations
- Search uses sample demo donor profiles only.
- Donor form saves data only in the current browser using localStorage; it does not send data to a shared database.
- Do not use real personal/health/contact details in this demo.
- Before a real public launch, add a secure backend/database, authentication, explicit consent, access controls, abuse prevention, and a process to verify donors with licensed blood banks.
- This prototype is not for emergency medical use.
