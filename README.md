# Dawat orders

Order system for DAWAT RESTAURANT: waiters punch KOTs, the kitchen marks them ready, the manager sees everything for billing in the POS.

## One-time Firebase setup (free)
1. Go to https://console.firebase.google.com and click **Add project** (any name, e.g. `dawat-orders`). Analytics can be off.
2. **Build > Firestore Database > Create database** (choose the Mumbai region `asia-south1`, start in production mode).
3. In Firestore, open the **Rules** tab, paste the contents of `firestore.rules`, and click **Publish**.
4. **Build > Authentication > Get started > Sign-in method > Anonymous > Enable**.
5. **Project settings (gear) > Your apps > Web (`</>`)**, register an app, and copy the `firebaseConfig` values.
6. Paste those values into `config.js` in this repo and commit.

## Open it
After GitHub Pages is on, open the github.io link on every phone and tablet, and use **Add to Home screen**.

First time: tap **Enter as manager**, set the manager PIN, create staff IDs, upload the menu CSV (columns `name, category, price`).

## Notes
- Orders reset at 5 am each day.
- PINs are a light lock to keep each person on their own screen. Anyone who has the link can open the app, so keep the link inside the team.
