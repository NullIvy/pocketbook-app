# Pocketbook

Personal finance app: wallet and cards, bills, split bill, net worth, reminders and a tax summary for SPT Tahunan. Your data lives in your own Google Sheet.

## First time (about 10 minutes)

1. **Google Sheet.** Open the Sheet link you were given and choose **Make a copy** (or create a new Sheet and paste `apps-script/Code.gs` into **Extensions → Apps Script**).
2. **Set up.** Reload the Sheet, then choose **Pocketbook → Set up (run once)** and allow access. Copy the API key it shows.
3. **Deploy.** In **Extensions → Apps Script**: **Deploy → New deployment → Web app**, execute as **Me**, access **Anyone**. Copy the URL ending in `/exec`.
4. **Connect.** Open the app link. In the setup screen choose **Your Google Sheet**, paste the URL and the key, press **Test connection**, then finish the setup.

**iPhone or iPad:** open the app link in Safari, tap **Share → Add to Home Screen**.
**Another device:** open the app link and do step 4 again. Your data syncs through the Sheet.

## Good to know
- Settings → Your data → **Download backup** now and then.
- Lost the key? In the Sheet: **Pocketbook → Show my API key**.

© 2026 Muhammad Rizki Firmansyah Bahtiar (NullIvy). All rights reserved, see [LICENSE](LICENSE).
