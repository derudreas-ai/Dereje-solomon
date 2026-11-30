# Digaf cal
> **Access Beyond Limit**

A fast, mobile-first Progressive Web App (PWA) designed for Digaf loan officers and staff to calculate monthly installments, upfront charges, net cash-on-hand, and reducing-balance amortization schedules in Ethiopian Birr (ETB).

## Features

* **Loan Product Presets:** Pre-configured defaults for *Muya Collateral* and *Minda and Muya 365*, with editable rates and terms.
* **Complete Fee & Charge Summary:** Automatically computes Service Charge, VAT on Service Charge, Life Insurance, Stamp Duty, Disaster Recovery, Total Charges, Net Cash on Hand, and Salary Guarantee (3 installments).
* **Reducing-Balance Amortization Schedule:** Generates a detailed month-by-month repayment table showing Opening Balance, Installment, Interest, Principal, and Closing Balance.
* **Custom Splash Screen & PWA Support:** Includes a branded welcome splash screen (`splash.png`) and `manifest.json` so the app can be installed directly onto Android, iOS, and desktop home screens.
* **Zero External Dependencies:** Built with pure HTML, CSS, and vanilla JavaScript.

## Project Structure

```text
├── index.html       # Main application (UI, splash screen, styles, and calculator logic)
├── manifest.json    # PWA configuration (app name, motto, theme colors, and icons)
├── splash.png       # Launch splash screen image
├── icon-192.png     # Home screen icon (192x192)
├── icon-512.png     # Home screen icon (512x512)
└── README.md        # Project documentation
```

## Setup & Local Testing

Because browsers require a local or hosted HTTP/HTTPS server for `manifest.json` and PWA features to work:

1. Open the project folder in **VS Code** and click **Go Live** (using the Live Server extension), **or**
2. Start a quick local server from your terminal:
   ```bash
   python3 -m http.server 8080
   ```
3. Visit `http://localhost:8080` in your browser.

## Installing on Mobile & Desktop

* **Android (Chrome):** Open the hosted link, tap the **three-dot menu (⋮)**, and choose **Install app** or **Add to Home screen**.
* **iOS (Safari):** Open the hosted link, tap the **Share** button, and choose **Add to Home Screen**.
* **Desktop (Chrome / Edge):** Click the **Install** icon on the right side of the address bar.

## Disclaimer

Confirm all interest rates, service charge percentages, stamp duty rules, and repayment methods with official Digaf policy prior to live client disbursements.
