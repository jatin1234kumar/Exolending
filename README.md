# ExoLending

A personal lending and repayment tracker built with HTML, CSS and vanilla JavaScript.

## Run it
1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. Create a password (minimum 8 characters).
4. Add borrowers and lending records.

**Recommended:** Run from a local server or HTTPS so the browser's Web Crypto API is available. For example, in this folder run `python -m http.server 8000`, then open `http://localhost:8000`.

## Included
- Dashboard cards for pending amount, danger amount and active borrowers.
- Borrower profiles and searchable lists.
- Rounded colour-coded transaction cards (normal / safe / danger).
- Expandable lending and repayment history.
- Partial repayments and additional lending.
- Day counter based on the oldest still-unpaid lending entry.
- Safe and danger status selection becomes available after 30 days.
- Light/dark mode and hide/show money.
- Encrypted local browser storage using PBKDF2 + AES-GCM.
- Change password, lock screen, encrypted backup and restore.
- Excel workbook export with formatted sheets and chart images.

## Important notes
- Data is stored in the browser on this device only. Clearing browser site data or using a different browser/device can remove or make the records unavailable. Export backups regularly.
- If you forget the password, the encrypted records cannot be recovered.
- Excel export loads ExcelJS from a CDN and therefore requires an internet connection.
- This is a personal record-keeping tool, not a bank, credit bureau, or legal proof of debt.
