# Privacy Policy for OrthoAlign

**Effective Date:** December 18, 2026  
**Last Updated:** December 18, 2026

OrthoAlign ("we," "our," or "us") provides an Android application for measuring orthopedic radiograph and posture angles, saving alignment cases, and generating AI-assisted surgical planning notes and literature references. This Privacy Policy explains how OrthoAlign collects, uses, stores, and shares information when you use the app.

## 1. Medical Disclaimer

OrthoAlign is intended for educational, documentation, and clinical decision-support purposes only. It is **not** a certified medical device and is not intended to diagnose, treat, cure, or prevent any disease. All measurements and AI-generated notes must be independently verified by a qualified healthcare professional before making clinical decisions.

## 2. Information We Collect

- **Account Information (Google Sign-In):** If you choose to sign in with Google to save cases or sync your AI usage allowance, we receive your basic Google account identifier, email address, display name, and profile photo through Firebase Authentication.
- **Images & Camera:** If you grant camera permission or select a photo from your device, the image is processed to display and measure angles on your screen. Raw image files are **not** uploaded to our cloud database for long-term storage.
- **Saved Case Data:** When signed in, cases you explicitly save are stored in your private Google Firebase Firestore account. Saved data may include case titles, anatomical regions, clinical notes, angle measurements, AI-generated summaries and planning notes, verified PubMed article references (PMIDs), image reference labels, and timestamps.
- **AI Usage Quota:** To manage the free allowance (10 AI measurements and 10 AI plans) and subscription access, we track usage counts on your device and sync them to your Firebase Firestore account when signed in.
- **Subscription & Billing Information:** Monthly and yearly subscriptions are processed exclusively by Google Play Billing. We receive purchase status and entitlement confirmation from Google Play, but we never see, collect, or store your payment card or banking details.
- **Security & Technical Data:** OrthoAlign uses Firebase App Check (with reCAPTCHA Enterprise) to verify that requests come from the genuine app and to prevent abuse. This may process basic device and app integrity signals.

**Please avoid uploading or typing unnecessary patient-identifying information** (such as full names, dates of birth, medical record numbers, or visible patient labels on X-rays) into notes or images.

## 3. How We Use Information

We use the information described above only to:

- Provide angle measurement, case saving, and account sync features.
- Run AI-assisted landmark detection and surgical planning when you explicitly tap an AI action.
- Retrieve peer-reviewed literature references from PubMed based on anatomical/clinical query terms.
- Manage your free AI usage allowance and Google Play subscription status.
- Protect the app against fraud, spam, and unauthorized access.

We do **not** sell your personal information, and we do **not** use third-party advertising trackers.

## 4. Third-Party Services

OrthoAlign relies on the following services to function:

- **Google Firebase (Authentication, Cloud Firestore, App Check, and Firebase AI Logic / Gemini)** — sign-in, private cloud case storage, usage quota sync, abuse protection, and on-demand AI analysis. ([Google Privacy Policy](https://policies.google.com/privacy))
- **Google Play Billing** — subscription purchases, renewals, cancellations, and purchase restoration. ([Google Play Terms](https://play.google.com/about/play-terms/))
- **NCBI PubMed E-utilities API** — searches public medical literature using clinical query terms (no personal account details are sent). ([NLM Privacy Policy](https://www.nlm.nih.gov/web_policies.html))
- **Google Images (optional reference browser)** — if you open the optional reference image browser inside the app, it loads Google web pages subject to Google's Privacy Policy.

## 5. Data Retention and Security

- Saved cases are stored in your private user space in Firebase Firestore and protected by user-scoped security rules so only your authenticated account can read or modify them.
- All network communications use encrypted HTTPS/TLS connections.
- You can delete individual saved cases directly inside the app at any time.

## 6. Your Rights and Data Deletion

You may request access to, correction of, or full deletion of your OrthoAlign account and all associated cloud data (including saved cases and usage records) by emailing us at **navid.mgd@gmail.com** with the subject line **"OrthoAlign Data Deletion Request"** from the email address associated with your account. We will process deletion requests within 30 days.

You can manage or cancel your subscription at any time through **Google Play Store → Payments & subscriptions → Subscriptions**.

## 7. Children's Privacy

OrthoAlign is not directed to children under 13 (or the applicable minimum age in your country). We do not knowingly collect personal information from children.

## 8. Changes to This Policy

We may update this Privacy Policy from time to time as the app evolves. Any updates will be posted on this page with an updated "Last Updated" date.

## 9. Contact Us

If you have questions about this Privacy Policy or how your data is handled, contact us at:

- **Email:** navid.mgd@gmail.com
- **App:** OrthoAlign
