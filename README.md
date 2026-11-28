<p align="center"><img src="assets/logo.png" width="180" alt="Hello Saathi logo"></p>

# Hello Saathi
**Technology made simple. Independence made possible.**

Hello Saathi is a patient, voice-first digital companion for elderly people in India — especially those living alone. It **teaches** them to use their phone one step at a time, **assists** with everyday tasks, and **guards** them against online scams. It speaks **English, हिन्दी and मराठी**.

> 🔗 **Live demo:** _add your Netlify / GitHub Pages link here_

## What it does

| Area | What a user can do |
|---|---|
| 🎙️ **Talk to Saathi** | Tap the big mic and speak naturally ("I want to buy milk and bread"). Saathi detects the language and replies in the same language, by voice and text. Typing works too. |
| 🛒 **Shopping** | Compares Zepto and BigBasket items side by side, finds the **real best value** (price per litre/kg/piece, not just the biggest discount), explains why in plain words, builds a basket, then opens each product in the real store app. Saathi **always stops before payment**. |
| 🛡️ **Safety guardian** | Checks links, messages and QR codes **without opening them**. Rates links as *Dangerous / Suspicious / Unverified / No issues found* (never simply "safe"). Spots OTP requests, fake KYC, lottery and electricity-cut scams, look-alike bank sites, and "scan to receive a refund" UPI tricks. A protected inbox shows automatic alerts. |
| 📚 **Learn** | Interactive lessons: send a photo on WhatsApp, make a video call, spot a fake message, order groceries, check a QR code. Each step has **I've done this**, **Help me**, **What does this mean?** and **Read aloud**. |
| 👨‍⚕️ **Find a doctor** | Asks the user's location (or city) and the kind of doctor, then opens **real doctors and appointment slots on Practo** and nearby hospitals on Google Maps, with a step-by-step booking guide. Saathi never diagnoses. |
| 📞 **Family** | Sign in with **name + 4-digit Saathi PIN**. Big dial pad, save contacts, one-tap **Call** (opens the phone app with the number ready) and WhatsApp. Emergency 112 and cyber-fraud helpline 1930. |
| 🔎 **Search** | "Search Google for cricket rules" — answers in the user's language with a button to the real Google results. |

Accessibility: very large text, a text-size button, high contrast, light and dark mode, big touch targets, voice on/off, and every action gives clear feedback.

## Run it
It is a single file — no build step.

- **Quickest:** open `index.html` in Google Chrome.
- **Host it (recommended):** drag this folder onto <https://app.netlify.com/drop>, or enable **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).
- Voice input works best in **Chrome on Android or desktop**. Phone-call links work on a real phone.

## Online accounts (optional)
By default, names and contacts are saved on the device. To let users sign in on **any phone** with their name + PIN, connect a free Supabase project — see [`docs/CLOUD_SETUP.md`](docs/CLOUD_SETUP.md) and [`supabase/setup.sql`](supabase/setup.sql), then fill in `SAATHI_CLOUD` near the top of the script in `index.html`.

Privacy by design: the name + PIN are turned into a secret ID and an encryption key **on the phone**. Contacts are **encrypted before upload**, so the database cannot read them, and nobody can list accounts. Only the public *anon* key goes in the page — never the `service_role` key.

## How it works
- **Frontend:** one `index.html` — plain HTML, CSS and JavaScript (no framework), Mukta font for Latin and Devanagari.
- **Voice:** Web Speech API (`SpeechRecognition` for listening in `en-IN`, `hi-IN`, `mr-IN`; `speechSynthesis` for speaking). Includes a built-in **"Check my microphone"** tool.
- **Safety engine (runs on the device):** URL parsing, look-alike brand detection (e.g. `amaz0n`, `sbi-kyc…`), risky domain endings, link shorteners, IP-address and `@` tricks, scam-phrase detection in English / Hindi / Marathi, and UPI QR analysis.
- **QR reading:** [jsQR](https://github.com/cozmo/jsQR) (and the browser's `BarcodeDetector` where available); [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) for sample codes.
- **Storage:** `localStorage` on the device; optional Supabase (Postgres) with client-side AES-GCM encryption.

## Honest limits (what is real vs. guided)
- **Shopping:** product prices in the comparison are estimates. Zepto and BigBasket do not let other apps add to a user's cart, so Saathi opens each exact product in the real store and the user taps *Add*. A future Android version could tap *Add* for them using Android Accessibility (with permission).
- **Doctors:** real doctors and slots are shown on Practo; booking happens there.
- **Safety:** checks use on-device rules and a small demo blocklist. A production version would add live threat feeds such as Google Safe Browsing.
- **Background protection** across other apps (SMS, WhatsApp) needs a native Android app with the user's clear permission; a web app cannot read other apps.
- **Login** uses name + 4-digit PIN for the hackathon; production should add SMS OTP verification.

## Folder structure
```
index.html            the whole app
assets/               logo and Saathi robot images
docs/CLOUD_SETUP.md   how to switch on online accounts
supabase/setup.sql    database setup (copy into Supabase SQL editor)
```

## Team
Built for a hackathon by _[your names here]_.
