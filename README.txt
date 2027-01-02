AFRIN Commercial Accounting - starter prototype

Files:
- index.html: application
- manifest.json: PWA metadata
- service-worker.js: offline app shell cache
- icon-192.png / icon-512.png: app icons

Run locally:
1. Extract the ZIP.
2. Upload all files to the same GitHub repository folder (usually repository root).
3. Enable GitHub Pages in Settings > Pages, deploying from the main branch and root folder.
4. Open the published HTTPS URL. Use the browser menu > Install app / Add to Home screen.

Important limitations:
- Current version stores data locally in the browser on one device. It does NOT sync data between devices or users.
- One-time licence is not implemented. A secure licence requires a server-side activation/validation service; a client-only code can be bypassed.
- GST, invoice printing/PDF, stock valuation, returns, bank reconciliation, customer-specific ledgers, edit/void audit trail, multi-user roles and production-grade accounting controls are not implemented.
- Backup JSON is not encrypted. Store backups securely.
- Test with dummy data and have accounting logic reviewed before commercial sale.
