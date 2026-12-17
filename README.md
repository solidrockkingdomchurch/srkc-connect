# SRKC Welcome & Connect — Mega Hedge Convention 2026

A responsive, animated Solid Rock Kingdom Church welcome and connection website.

## What's included
- `index.html` — responsive website, animations, convention information, countdown and connect form
- `assets/srkc-logo.webp` — SRKC logo used in the site
- `Code.gs` — Google Apps Script endpoint that saves submissions to Google Sheets

## Convention information currently displayed
- Mega Hedge Convention 2026
- 23–27 December 2026
- Daily meetings: 5:00 AM and 5:00 PM
- Theme: “Christ in You, the Hope of Glory” — Colossians 1:27
- Venue: Mini Stadium, West Itam Secondary School, Itam, opposite NNPC Mega Station, Ikot Ekpene Road, Uyo, Akwa Ibom State, Nigeria

Please verify venue and programme details with the church before public promotion.

## Connect the registration form to Google Sheets
1. Create a Google Sheet for SRKC Connect responses.
2. Open **Extensions → Apps Script**.
3. Replace the editor contents with `Code.gs` and save.
4. Choose **Deploy → New deployment → Web app**.
5. Set **Execute as: Me** and access to **Anyone**, if permitted by your church account.
6. Deploy, authorize, and copy the Web App URL ending in `/exec`.
7. Open `index.html` and replace `PASTE_YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE` with that URL, keeping the quotation marks.
8. Save the file.

The script creates a tab named `SRKC Connect Responses` when the first response arrives.

## Publish on GitHub Pages
1. Create a repository named `srkc-welcome-connect`.
2. Upload `index.html`, `Code.gs`, and the `assets` folder (with `srkc-logo.webp`) to the repository root. `Code.gs` is for Apps Script; it does not need to be hosted on GitHub Pages.
3. In the repository, open **Settings → Pages**.
4. Choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. The URL will look like `https://YOUR-USERNAME.github.io/srkc-welcome-connect/`.

## QR code
Only generate and print the QR code after the live GitHub Pages URL is working and a test submission has been confirmed in Google Sheets. Point the QR code to the final website URL. Caption suggestion: **SCAN TO CONNECT WITH SRKC**.

## Important testing note
The browser form uses a `no-cors` request to Apps Script, so the browser cannot read the server's response. After deploying, submit a test entry and verify that a new row appears in the Google Sheet before announcing the form as live.


Watch Live: channel-based embed may not work for all broadcasts; replace iframe src with https://www.youtube.com/embed/VIDEO_ID for the scheduled broadcast if necessary. Update giving.html with verified bank details before publication. Upload giving.html alongside index.html.


Upload both index.html and giving.html to the same GitHub Pages directory. Replace the three bank placeholders in giving.html only after official confirmation.
