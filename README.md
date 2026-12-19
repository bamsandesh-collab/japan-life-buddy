# Kagaz Sathi — Japan Life Buddy

A small, mobile-friendly helper for international students in Japan. The first MVP focuses on reading Japanese paperwork, checking a translation, and tracking tasks with due dates.

## Try it

After GitHub Pages is enabled, open the Pages URL on your phone or computer. On supported mobile browsers, use **Add to Home Screen** to install it like an app.

## What works

- Select a photo of printed Japanese text and run OCR in the browser with Tesseract.js.
- Edit/check extracted text and optionally open Google Translate in Nepali or English.
- Create, complete, and delete a local checklist with due dates, categories, and notes.
- Store the checklist in the current browser and device.
- Enable browser notifications for due/overdue tasks while the app is open.
- Cache the app shell for repeat visits/offline loading after the first visit.

## Privacy and limitations

Photos are processed in the browser and are not uploaded to this app. The OCR library and Japanese language data are downloaded from public CDNs when needed. If you choose **Open translation**, the text is sent to Google Translate. Tasks stay in this browser's local storage; they are not synchronized across devices. Notifications require permission and the app to remain open. OCR and machine translation can be wrong, so verify official instructions and deadlines with the issuer. This is an independent project, not a government service.

## Run locally

Serve this folder over localhost or HTTPS (service workers do not work from a `file://` URL). No build step is required.
