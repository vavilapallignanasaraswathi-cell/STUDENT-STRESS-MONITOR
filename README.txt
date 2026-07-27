Calm Compass - Program Files
=============================

IMPORTANT - please read this first
-----------------------------------
This website is a single-page, front-end-only application - there is no
separate server/backend program (like a Node.js, PHP, or Python server)
to run yourself. All UI logic runs inside the user's browser, but the
application DATA (students, teachers, assessments, departments, questions,
recommendations, notifications, audit log) now lives in Firebase Realtime
Database instead of the browser's local storage - so it's shared and kept
in sync across every device and browser that signs in, in real time.

1) FRONTEND (what the user sees and interacts with)
   - index.html   -> Page structure/markup (all screens: login, student
                      view, teacher view, admin view, etc.)
   - styles.css   -> All visual styling/design (colors, layout, animations)

2) DATA + LOGIC LAYER (runs in-browser, talks to Firebase)
   - app.js       -> All the application logic: the Store object (reads/
                     writes the whole database as one object via Firebase
                     Realtime Database's get()/set()), a realtime listener
                     that auto-refreshes the screen when data changes on
                     another device, user authentication, scoring/
                     assessment logic, admin CRUD operations (add/edit/
                     delete students & teachers), report generation, audit
                     logging, backup/restore, etc.

                     The only thing still kept in the browser's local
                     storage is which account is currently signed in on
                     THIS browser (the "session") - that's per-browser UI
                     state, not shared app data, so it doesn't need to sync.

How to run it
--------------
Just open index.html in a browser. All three files (index.html, styles.css,
app.js) must stay in the same folder together, since index.html links to
the other two by relative filename.

Note: app.js is loaded with <script type="module" src="app.js"> in
index.html because it uses Firebase's `import` statements. Don't remove
that `type="module"` attribute, and don't rename/move app.js relative to
index.html, or the app won't load.

If you deploy this to a real web host (Netlify, GitHub Pages, Firebase
Hosting, etc.), no extra backend setup is needed - the Firebase project
referenced in app.js is already live and configured. Just make sure the
Firebase project's Realtime Database security rules allow the reads/
writes your rollout needs (e.g. authenticated access only vs. open access
for a class demo).

Fix included in this version
------------------------------
Same modal fix as before: Add/Edit Student and Add/Edit Teacher no longer
open greyed-out and unclickable. See app.js for the two
"document.body.appendChild(...)" lines that resolve it (search for
"studentModal" / "teacherModal").
