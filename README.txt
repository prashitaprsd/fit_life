FIT LIFE — prototype app

CONTENTS
- index.html: complete responsive web app
- manifest.webmanifest and sw.js: basic installable/offline PWA support

RUN
1. Unzip this folder.
2. Open index.html in a modern browser for local use.
3. For install prompt and service worker/offline support, deploy the folder to an HTTPS static host.
4. On Android Chrome, open the deployed site and use Install app / Add to Home screen.

FEATURES
- Workout set/repetition/weight tracking, rest timer, session summary
- Exercise library with coaching cues and common mistakes
- Food diary with calorie and macro entry
- Cardio logging with MET-based calorie estimates
- Steps, water, weigh-ins, personal records
- Mifflin–St Jeor BMR/TDEE calculator

IMPORTANT LIMITATIONS
This is a local-first prototype. Data stays in browser localStorage on the current device/browser.
It does NOT include public user accounts, cloud sync, shared food database, AI, medical advice,
or a production backend. Do not enter sensitive information on a shared device. Calorie burn
and energy requirements are estimates. A production public release needs authentication,
database access rules, privacy policy, security review, hosting and testing.
