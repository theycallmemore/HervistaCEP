HERVISTA — FRESH STATIC WOMEN EMPOWERMENT WEB APP
================================================

IMPORTANT: This version does NOT use PHP, XAMPP, Node.js, npm, Express or a local database.
It is a static HTML/CSS/JavaScript website. Firebase is an optional cloud backend.

FILES
-----
index.html          Main website
styles.css          Responsive design and visual styling
app.js              Search, filters, saved opportunities, forms, account UI and Firebase logic
firebase-config.js  Paste your Firebase Web App configuration here
firestore.rules     Starter Firestore security rules

QUICK START (DEMO MODE)
-----------------------
1. Extract this ZIP into any folder.
2. Open index.html in a modern browser.
3. Browse opportunities, search, filter, save items, switch theme and submit a sample request.
4. In demo mode, account details, saved opportunities and requests are stored only in that browser's local storage.
   Demo-mode passwords are not secure authentication and must never be used for real accounts.

FIREBASE CLOUD SETUP (NO NODE.JS / NO XAMPP)
--------------------------------------------
1. Visit https://console.firebase.google.com/ and create a Firebase project.
2. Add a Web App in Project settings and copy the Firebase config object.
3. The supplied firebase-config.js is prefilled for the Firebase project ID hervistacep. If you use a different Firebase project, replace these values with that project’s Web App config. Never paste service-account keys or private credentials.
4. In Firebase Authentication > Sign-in method, enable Email/Password.
5. Create a Cloud Firestore database.
6. Open Firestore Rules, paste the contents of firestore.rules and publish them.
7. Host the folder as a static site using a static hosting service (for example Firebase Hosting, GitHub Pages or Netlify).
   Static hosting requires no Node.js runtime for the app. If you use Firebase Hosting, its optional CLI setup may use Node.js;
   alternatively, deploy the same static files with a hosting provider's browser-based upload/deployment flow.
8. Add your hosted domain to Firebase Authentication > Settings > Authorized domains.
9. Test registration, login, password reset, profile, and support request flows using your own project.

WHY HOSTING IS RECOMMENDED
--------------------------
Some browsers restrict module/network behaviour when opening files with file://. This app uses Firebase's browser CDN SDK,
so demo mode should be usable by opening index.html, but Firebase cloud functionality is best tested on an HTTPS static host.
No application server or Node.js backend is required: Authentication and Firestore are provided by Firebase.

FEATURES
--------
- Responsive mobile/tablet/desktop layout and dark theme toggle
- Searchable, filterable opportunity directory with official links
- Save/unsave opportunities and export saved list to JSON
- Demo account mode; Firebase Email/Password registration/login/logout/reset when configured
- Mentorship and support request forms with local demo storage or Firestore submission
- Accessibility labels, keyboard escape handling and Ctrl/Cmd+K search shortcut
- Starter learning resources and India-focused official resource links

CONTENT & SAFETY NOTES
----------------------
- Opportunity cards are a starter directory, not live-verified listings. Confirm eligibility, deadlines, and terms on each official site.
- The app is not a government agency, counselling service, or emergency response service.
- In India, the emergency number is 112. Do not use this app as an emergency service.
- The supplied Firestore rules are a starter baseline. Review and test rules before production use, especially public request abuse,
  retention, privacy, access controls and any future admin dashboard.
- Firebase web config is intended to be visible in client-side apps; Firestore Security Rules and Authentication are what protect data.
- Never put passwords, API secrets, service-account keys or private credentials into frontend files.


GOVERNMENT SERVICES DIRECTORY
The Government Services for Her section links to official portals for myScheme, Ministry of Women and Child Development, National Scholarship Portal, National Career Service, SHe-Box, Women Helpline 181, Emergency 112 and Stand-Up India. Verify eligibility, deadlines, service availability and application instructions on each official portal. Hervista is not a government agency and does not process applications.
