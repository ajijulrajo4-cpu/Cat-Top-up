# Cat Top Up

Responsive Bengali top-up storefront assembled from the supplied HTML, account configuration and images.

## Run locally
1. Install Node.js 18 or newer.
2. Open this folder in a terminal.
3. Run `npm start`.
4. Open `http://localhost:3000`.

## Before accepting real payments
- Set your real support/social links in `account.js`.
- Add a secure backend for order creation and admin order management.
- Configure official bKash/Nagad/Rocket payment integration or display verified manual-payment instructions.
- The current supplied HTML includes front-end/demo flows; it does not verify payments or deliver top-ups automatically. Do not claim an order is paid until confirmed server-side.

Some product image filenames were not present among the uploaded assets, so the closest supplied images are used as placeholders. Replace them with the correct artwork when available.
