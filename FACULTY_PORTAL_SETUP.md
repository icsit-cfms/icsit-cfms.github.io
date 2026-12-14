# GitHub Pages faculty login — staged development only

## Current state
- OAuth origin: `https://icsit-cfms.github.io` (registered by the administrator).
- GitHub Pages is served from the public `main` branch. This `faculty.html` file is staged in the **development branch only**, not live yet.
- Apps Script currently deployed version 2 has the **old** `Code.gs` and no bridge file. The bridge cannot work until the Google-side code is updated and a new deployment version is published.
- Uploads must remain disabled. This is an experimental integration; Apps Script iframe embedding may be blocked by Google/browser CSP or third-party cookie rules. The next browser test will establish whether this zero-cost architecture is viable. Never bypass authorization by trusting a browser-supplied email.

## Actions needed before browser testing
1. In Google Apps Script, signed in as `rafiyz.uap.data@gmail.com`, replace `Code.gs` with the current **private** development-branch `apps-script/Code.gs`.
2. Add a new HTML file named **Bridge** and paste `apps-script/Bridge.html`. Keep the existing `Index.html` and script properties.
3. Save and choose **Deploy → Manage deployments → Edit (pencil) → Version: New version → Deploy**. This keeps the same web-app URL. Verify that opening the URL with `?mode=bridge` in place of the original query renders a blank bridge page, and that the URL is the same deployment ID already stored in `faculty.html`.
4. Copy the complete public Google **OAuth Web application Client ID** ending in `.apps.googleusercontent.com` from Google Cloud Console → Google Auth Platform → Clients. Do **not** copy or disclose the client secret. Replace `REPLACE_WITH_YOUR_WEB_OAUTH_CLIENT_ID` in the **public repo** `faculty.html` (the client ID itself is designed to be public).
5. Preview the GitHub Pages site on a nonproduction preview/PR branch, then merge `faculty.html` into `main` only after review. Its planned URL is `https://icsit-cfms.github.io/faculty.html`.
6. Test sign-in on that GitHub Pages origin. Verify that a registered test user can view only assigned courses, an unregistered account gets denied, and that expired tokens are rejected. Test browser console errors and iframe restrictions.
7. Keep `ENABLE_UPLOADS=false` until successful tests with dummy data; do not use confidential course documents or student information.

## Communication design
Google Identity Services on **GitHub Pages** obtains a Google ID credential. The credential is posted **only in memory** to a sandboxed Apps Script HTML bridge iframe using `postMessage` with strict origin and window-source checks. `Bridge.html` invokes server-side `google.script.run.viewData` or `saveSubmission`. The backend verifies each token's issuer, audience, expiry and Google-verified email, then checks the private Sheets faculty allowlist and course allocation for every call.

The design does not place an ID token in a query string or in localStorage. Because Apps Script embedding behavior may vary by browser/platform, it is **unverified until tested**. If Google blocks iframe use, a same-origin backend/hosted proxy with a supported CORS and authentication design will be needed instead. Do not publish a less secure JSONP or client-only authorization workaround.

## Privacy
Never copy the Faculty, Allocations, Submissions or AuditLog tabs to the public GitHub Pages repository. Database and upload folders stay private. The public site contains only public identifiers and no OAuth client secret or Google Script Properties.
