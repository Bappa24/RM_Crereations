RM Creation | Reviewed Local Demo
=================================
This build is LOCAL ONLY. Do not deploy or collect real payments.
1. Keep existing emulator-data and functions/node_modules; do not overwrite them.
2. Ensure firestore.local.rules exists (NOT firestore.local.rules.json).
3. Prefer the configured Node.js 24 runtime. In project root, run:
   firebase emulators:start --config firebase.local.json --only auth,firestore,functions --import=./emulator-data --export-on-exit=./emulator-data
4. In a second PowerShell terminal in project root, run:
   New-Item -ItemType Directory -Force demo-public | Out-Null
   Copy-Item index.html demo-public/ -Force
   Copy-Item css,js demo-public/ -Recurse -Force
   npx serve demo-public -l tcp://127.0.0.1:3000
5. Open http://localhost:3000. Use your existing emulator accounts.
6. For UPI use test@example only. Never scan or pay any QR. Verification is manual demo marking, not bank verification.
7. Reports use order placement dates in IST and current order status. Confirmed value is not cash collected. Bills are demo documents, not tax invoices.
8. Save branding and website content in the respective admin screens once to migrate earlier browser-only values. Existing orders and counters are unchanged.
9. Live hosting, real payment reconciliation, production authorization and deployment are NOT included.
