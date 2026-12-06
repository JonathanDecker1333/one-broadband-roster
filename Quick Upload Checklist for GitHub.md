Quick Upload Checklist for GitHub
In your GitHub account (JonathanDecker1333), open or create your repository (e.g., one-broadband-roster).

Click Add file → Create new file, name the file index.html, paste all the code above, and click Commit changes.

Open Settings → Pages, choose Deploy from a branch → main → / (root), and click Save.

Share the two URLs once published:

Guard Link (Team): [https://jonathandecker1333.github.io/one-broadband-roster/](https://jonathandecker1333.github.io/one-broadband-roster/)

Supervisor Link (You): [https://jonathandecker1333.github.io/one-broadband-roster/?supervisor=1](https://jonathandecker1333.github.io/one-broadband-roster/?supervisor=1) (Default PIN: 1234)

No — you only host the single file (security\_roster.html) once on one website (for example, on GitHub Pages or Render). Both links point to that exact same hosted site, just with ?supervisor=1 added at the end for you:



Guard Link (for your team): https://your-site-url/security\_roster.html



Opens directly in Normal Guard View (read-only, zero edit/add/delete buttons, zero PIN prompts).



Supervisor Link (only for you): https://your-site-url/security\_roster.html?supervisor=1



Opens the exact same site and live database, automatically pops up your Supervisor PIN prompt, and unlocks your Add/Edit/Delete and Sync \& Notify All Phones controls.



Why One Site with ?supervisor=1 Works Best

Shared Real-Time Sync: Because both URLs load the exact same app, any guard or shift you sync from your Supervisor link immediately updates on every guard's phone without needing separate servers or databases.



No Need to Remember the URL: Even if you open the regular Guard link on your phone, tapping the ONE BROADBAND SECURITY header title 5 times opens the Supervisor PIN box right away—and once unlocked, you can tap Copy Guard Link and Copy Supervisor Link directly inside the app.



Would you like help deploying security\_roster.html to your GitHub Pages (JonathanDecker1333) so you have both live URLs ready to share on your team's phones?



Supervisor PIN prompt, and unlocks your Add/Edit/Delete and Sync \& Notify All Phones controls.



Why One Site with ?supervisor=1 Works Best

Shared Real-Time Sync: Because both URLs load the exact same app, any guard or shift you sync from your Supervisor link immediately updates on every guard's phone without needing separate servers or databases.



No Need to Remember the URL: Even if you open the regular Guard link on your phone, tapping the ONE BROADBAND SECURITY header title 5 times opens the Supervisor PIN box right away—and once unlocked, you can tap Copy Guard Link and Copy Supervisor Link directly inside the app.



Would you like help deploying security\_roster.html to your GitHub Pages (JonathanDecker1333) so you have both live URLs ready to share on your team's phones?

Step 1: Host It Live on GitHub Pages (Free, HTTPS Required for Apps)

PWAs require an https:// address to install on phones.



Create a new public repository on your GitHub (JonathanDecker1333), e.g. one-broadband-roster.



Rename security\_roster.html to index.html and upload it to the repository along with the three supporting files in Step 2.



Go to Settings → Pages, set Source to Deploy from a branch (main / root), and click Save.



Your live links will be:



Team App Link (Guards): \[https://jonathandecker1333.github.io/one-broadband-roster/](https://jonathandecker1333.github.io/one-broadband-roster/)



Supervisor App Link (You): \[https://jonathandecker1333.github.io/one-broadband-roster/?supervisor=1](https://jonathandecker1333.github.io/one-broadband-roster/?supervisor=1)



Step 2: Add the PWA App Manifest \& Service Worker

Keep all three files in the exact same folder as index.html: manifest.json, sw.js, and firebase-config.js. Fill firebase-config.js with the Firebase web app config from Firebase Console. Do not use a service-account key or private key in a browser app. Enable Firebase Authentication's anonymous provider and create a Firestore database. Configure Firestore rules before enabling writes; the app's local supervisor password does not secure cloud writes.



1\. manifest.json (defines the app name, icon, and black/gold theme):

{

&#x20; "name": "One Broadband Security Roster",

&#x20; "short\_name": "OB Security",

&#x20; "start\_url": "./index.html",

&#x20; "display": "standalone",

&#x20; "background\_color": "#09090B",

&#x20; "theme\_color": "#D4AF37",

&#x20; "orientation": "portrait",

&#x20; "icons": \[

&#x20;   {

&#x20;     "src": "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='96' fill='%2309090B'/%3E%3Crect x='24' y='24' width='464' height='464' rx='80' fill='none' stroke='%23D4AF37' stroke-width='20'/%3E%3Ctext x='256' y='310' font-family='sans-serif' font-weight='bold' font-size='210' fill='%23D4AF37' text-anchor='middle'%3EOB%3C/text%3E%3C/svg%3E",

&#x20;     "sizes": "512x512",

&#x20;     "type": "image/svg+xml",

&#x20;     "purpose": "any maskable"

&#x20;   }

&#x20; ]

}
const CACHE\_NAME = 'ob-security-v1';

const ASSETS = \['./', './index.html', './manifest.json'];



self.addEventListener('install', (e) => {

&#x20; e.waitUntil(caches.open(CACHE\_NAME).then((cache) => cache.addAll(ASSETS)));

&#x20; self.skipWaiting();

});

self.addEventListener('fetch', (e) => {

&#x20; e.respondWith(

&#x20;   fetch(e.request).catch(() => caches.match(e.request))

&#x20; );<link rel="manifest" href="manifest.json">

<meta name="theme-color" content="#09090B">

<script>

&#x20; if ('serviceWorker' in navigator) {

&#x20;   navigator.serviceWorker.register('./sw.js');

&#x20; }

</script>

});
The 5-tap trigger in that version of index.html fails when opened as a local file (file:///...) on your PC because <script type="module"> is blocked by browser CORS security on local files—meaning the JavaScript never ran at all.



Because <script type="module"> won't execute when double-clicked directly from your PC folder (file:///), clicking the title 5 times does nothing.



Fix It Right Now on Your PC (2 Options)

Option 1: Open With ?supervisor=1 in Your Browser Address Bar (Fastest)

If you want to test the current file immediately using a local server (like VS Code Live Server or python3 -m http.server in your Crostini/Linux terminal):



Open the page via http://localhost:... (not file:///...).



Add ?supervisor=1 to the end of the URL in Chrome's address bar and press Enter (e.g., http://localhost:5500/index.html?supervisor=1).



Verification: The Supervisor Portal Login PIN box (1234) pops up immediately without needing to click 5 times.



Option 2: Remove type="module" So It Works Anywhere (Even Double-Clicked Locally)

If you want the file to work even when opened directly from a folder on your PC without a server, open index.html in VS Code and make these two small edits:



Change the opening script tag near line 476 from:



HTML

<script type="module">

to:



HTML

<script>

Remove the 3 Firebase import lines right underneath it (since standard <script> tags don't use ES import statements on local file:// pages):



JavaScript

import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";

import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";

import { getFirestore, doc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

Save index.html, refresh your browser on your PC, and click ONE BROADBAND SECURITY 5 times rapidly (within 1.5 seconds).



Verification: The Supervisor Portal Login modal appears on screen, and entering 1234 unlocks the Add Security form and Edit/Delete controls.



Want the Two Separate Files Instead (index.html + supervisor.html)?

If you'd rather have two separate files for GitHub—one plain Guard file (index.html) and one dedicated Supervisor file (supervisor.html) that opens straight to the PIN screen with zero hidden triggers—let me know and I'll generate both files ready to drop into your repository.


