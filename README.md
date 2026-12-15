# V1.8.22 — Free Progressive Web App (PWA)

This release adds installability while preserving the existing AST website, gallery, membership form and Google Apps Script submission code.

## PWA files added
- `manifest.webmanifest` — app name, colours, start URL and icons.
- `service-worker.js` — caches the app shell and selected images; does not intercept POST requests or cross-origin Google Apps Script calls. Includes future push-notification event handlers.
- `offline.html` — simple offline information page.
- `assets/pwa/` — app icons generated from the supplied official logo.

## Publish
Upload the extracted contents of `aista-main` to the existing GitHub Pages repository, keeping the `assets` folder and `CNAME`. GitHub Pages must serve the site over HTTPS.

## Install on phones
- Android: open `https://www.tast.org.in` in Chrome and use the website's **Install App** control or Chrome's Install option.
- iPhone/iPad: open the website in Safari → Share → Add to Home Screen.

## Important: push notifications are prepared, not activated
The service worker includes handlers for incoming push messages and notification taps. Actual push delivery still requires a secure push-subscription backend, VAPID public/private keys, a consent-based subscription UI, and an approved sender/notification workflow. No push subscriptions are created in this release. This avoids exposing private keys or changing the existing membership backend.

## Offline and membership behaviour
The service worker caches the app shell and selected static images. Membership POST requests, file uploads and Google Apps Script calls remain network-only and are never intercepted or queued offline. Members must be online to submit applications.

---

## V1.2.1 update

- Replaced the website logo with the latest official logo supplied for **The Association of Science Teachers**.
- Homepage, hero slideshow, About page and 1st–53rd conference archive from V1.2 are preserved.

# The Association of Science Teachers — Website Version 1.1.2

This update changes the public-facing name to **The Association of Science Teachers**, introduced as **In Continuation of AISTA**.

Included:
- User-supplied official logo
- Updated registered office address
- Active branch states: Bihar, West Bengal, Maharashtra, Delhi, Uttar Pradesh, Uttarakhand, Jharkhand and other regions
- Updated history and AISTA continuity statement
- Broader aims and objects from the supplied memorandum
- Membership fee/rule summary from the supplied rules
- Activities, conferences and gallery
- Temporary email/phone retained until official details are provided

## GitHub Pages
Upload/replace the files in the repository root and keep the `assets` folder intact.


## Version 1.1.2.1 visual fix
- Improved desktop header vertical alignment and spacing.
- Reduced navigation text size/gaps to prevent wrapping.
- Changed Become a Member from an oversized round pill to a compact rectangular rounded CTA.
- Improved mobile header sizing.


## Version 1.2 — About & Conference Archive
- Expanded the historical About/Journey section using the supplied 1956 origin information.
- Added the complete supplied 1st–53rd conference chronology (1956–2025).
- Added recent conference milestones: 51st Simultala (Jan. 2024), 52nd Kushinagar (2024), 53rd Rajgir/Nalanda (2025).
- Preserved the existing hero slideshow, logo, navigation, membership and contact sections.


## V1.8 — Membership Enrolment
The membership section has been digitised from the paper Membership Enrolment Form supplied by the Association. It includes Annual, Life, Personal and Institutional membership options and the form fields visible on the supplied document. No fee is assumed. The supplied form image is retained under `assets/membership-enrolment-form-reference.jpg`.


## V1.8.1 — Official Membership Fees
Membership fees and eligibility were updated from the rules supplied by the Association. The form now auto-populates the membership fee and calculates total payable including the ₹100 admission fee.


## V1.8.2 — Member Photo Upload
The membership form now includes a local photo upload control. Applicants can select a photo from a laptop/desktop file picker or from a mobile phone gallery. The browser shows a preview before submission and accepts image files up to 5 MB. Actual storage of the uploaded image in Google Drive will be connected in the Google Apps Script backend phase.


## V1.8.3 — Notices & Announcements restored
Restored the hero Notices & Announcements panel, scrolling updates, pause/play control, View All Notices link, and a dedicated Notice Board section. Notice data is also stored in `data/notices.json` for future approved updates.

## V1.8.4 — Hero Notice Position Fix
The Notices & Announcements panel is explicitly anchored to the far-right side of the hero slider on desktop/tablet widths. On smaller screens it moves to the bottom of the hero without disappearing.


## Version 1.8.5 — National Managing Committee
- Added a dedicated National Managing Committee section and navigation link.
- Public display is limited to names and designations, with a photo slot for each person.
- Replace the temporary initials placeholders with approved portrait files before publishing. To do so, add each image under `assets/committee/` and replace the corresponding `photo-placeholder` element in `index.html` with an `<img>` element using that image path.
- The published section does not show personal phone numbers, home addresses or email addresses.


## Version 1.8.6 — Registration details and office information
- Added a Registration & Continuity section based on the handwritten introduction supplied by the Association.
- Added registration number S000529/2025-26 and registration date 30 March 2026.
- Added the Head Office / Registered Office address and bank account details supplied by the Association.
- The account holder name is flagged for confirmation; verify the bank-registered account name and details before accepting payments.


## Version 1.8.7 — National Managing Committee photo update
- Replaced initials placeholders with the supplied individual committee photographs.
- Removed initials such as RP/BP/RS from the visible committee cards.
- Standardised card spacing, portrait dimensions, names and designations for desktop, tablet and mobile layouts.
- Public committee section intentionally excludes personal addresses and phone numbers.


## Version 1.8.8 updates
- Removed the repeated Registered Office address from the Contact section.
- Updated the official phone number to 9631174778.
- Removed the clarification in brackets after the bank account name.
- Removed the duplicate address card from the National Network section; visitors are directed to the single Registered Office & Contact section.
- Updated the footer to show the same Head Office / Registered Office address.


## V1.8.10 — PDF Notices and Membership Signature
- Latest Updates and the Notice Board now render from `data/notices.json`.
- Add an approved PDF to `assets/notices/` and set its `pdfUrl` in `data/notices.json` to publish a downloadable notice in both places. See `docs/PUBLISHING_NOTICES_WITH_PDF_V1_8_10.md`.
- Improved contrast of the membership enrolment declaration.
- Added applicant signature image selection and browser preview (maximum 5 MB).
- Important: the static form does not yet send/store application data, photo, or signature; a secure backend is required for live collection.


## V1.8.12 — Tablet layout and administrative registration banner
- Fixed the hero layout at tablet and medium viewport widths: Latest Updates now sits below the hero text rather than overlapping it.
- Kept the side-by-side hero layout on wider desktop screens and made the tablet/mobile layout responsive.
- Restored the light-yellow Administrative Update panel and combined the continuity statement with Registration No. S000529/2025-26 in the same panel.
- Preserved the current official contact, membership, notice, and committee content.


## V1.8.13 — Membership application-first workflow
- Payment is disabled during application submission; membership fees remain informational only.
- Applicants submit details, photo and signature for committee review.
- Added Google Apps Script backend starter at `backend/MembershipAppsScript.gs` for Google Sheets storage and email notification to `tastorg.india@gmail.com`.
- Follow `docs/MEMBERSHIP_APPLICATION_WORKFLOW_V1_8_13.md` to create the sheet, deploy the endpoint and configure `MEMBERSHIP_SUBMISSION_URL` in `script.js`.
- The live form does not store/send applications until the one-time backend deployment is completed and the URL is added. Test before announcing applications are open.


## V1.8.14 — 54th Conference Notice and NEW label
- Added the original two-page scanned invitation as one downloadable PDF at `assets/notices/54th-conference-invitation-dec-2026.pdf`. The original page content, signatures, stamps and handwritten marks are preserved.
- Added the official conference notice at the top of `data/notices.json`; it appears in both the homepage Latest Updates ticker and the Notice Board.
- Added a `NEW` label to the conference notice in both places. The label is scheduled to display through 29 November 2026 and then disappear automatically.
- The notice links directly to the downloadable PDF. No existing membership or website sections were intentionally changed.


## V1.8.15 — Hero conference invitation download
- The moving Upcoming Conference strip below the hero is now a direct download link to the original signed invitation PDF.
- Added a clear `DOWNLOAD INVITATION` cue while keeping the existing conference text, colors and scrolling announcement style.
- The strip uses the same PDF already linked from the Notice Board and Latest Updates.

## V1.8.19 — Updated 54th Conference Invitation
- Replaced the 54th Conference invitation PDF with the latest invitation artwork supplied for 12–13 December 2026.
- Added a matching JPG copy under `assets/notices/`.
- Existing invitation download links continue to use the same PDF path; no membership/backend settings were changed.
\n\n## V1.8.21 update\n- Expanded permanent address field for easier entry on mobile and desktop.\n- Corrected year-wise 2024 and 2019 conference photo assignments; retained 2015 and undated historical archives.\n- Enabled larger photo viewing and direct download for every gallery year.\n- Added 2024 and 2019 conference group photographs to the existing homepage slideshow without removing selected slides.\n- Updated footer copyright wording.\n

## 54th Conference (12–13 December 2026)
The News & Events feature has been updated with the 54th All India Science Teachers Conference and National Science Seminar, including its focal theme, venue, lead photograph, ten-photo gallery and downloadable photo report PDF. The gallery is linked from the main navigation. A suggested social-media caption is included in `docs/54th_Conference_2026_Social_Media_Caption.txt`.


## V1.8.24 — 54th Conference completed-event update
- Removed the completed conference invitation from the moving announcement and notice feed.
- Added the 2026 54th Conference milestone to the journey timeline and conference archive.
- Promoted the completed Siwan conference photo gallery and PDF report in Notices & Announcements.
- Added all ten 2026 conference photographs to the existing hero slideshow.
