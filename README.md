# Taylor-Naap-Book

#  माप वही (Marathi Digital Naap Book)

A fast, **100% offline Progressive Web App (PWA)** built for local Marathi tailoring shops to replace paper measurement diaries with an alphabetical (`A–Z`) digital measurement register.

---

## ✨ Key Features

- **🔤 Alphabetical `A–Z` Directory & Live Search:** Automatically sorts all saved customers alphabetically with quick-jump `A–Z` letter pills and instant name search.
- **📏 Marathi Cutting-Table Measurements:** Pure numeric input fields in Marathi (**उंची**, **छाती**, **बाही लांबी**, **मागचा गळा**, **पुढचा गळा**, **दंडघेर**, **कंबरघेर**) plus a free-text **डिझाईन** notes box.
- **📅 Automatic Date & Measurement Age Reference:** Automatically stamps every saved record with the exact measurement date and displays how many days/months ago it was taken (*e.g., `4 महिन्यांपूर्वी`*) so the tailor knows whether to re-measure.
- **📲 1-Tap WhatsApp Karigar Slip:** Formats the customer's Marathi measurements and design notes into a clean WhatsApp message ready to share with stitching workers.
- **💾 Zero-Backend Local Storage + JSON Backup:** Runs completely offline using browser `localStorage` and Service Worker caching (`sw.js`), with 1-click `.json` Backup & Restore.

---

## 📂 Project Structure

```text
Priya-Taylor-Naap-Book/
├── index.html      # Complete UI, Marathi Naap fields, A-Z search & localStorage logic
├── manifest.json   # PWA configuration for standalone Android APK installation
├── sw.js           # Service worker for offline caching
└── README.md       # Project documentation
