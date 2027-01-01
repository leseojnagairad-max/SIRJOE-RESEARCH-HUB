SIR JOE RESEARCH HUB — HYBRID OPTIMIZED PACKAGE

CONTENTS
- index.html: lightweight main hub
- apps/: Grade 7, Grade 8, Grade 9, Grade 10, NSTF, and SDG interactive learning spaces
- assets/: all 153 original booklet/comic JPEG page images

WHAT WAS OPTIMIZED
- Main HTML reduced from about 34.76 MB to about 30 KB.
- Six large embedded learning applications are now separate HTML files and load only when opened.
- 153 original booklet/comic images are preserved as separate JPEG assets rather than embedded as Base64 in the main HTML.
- Existing page content and visual assets were retained.

OFFLINE USE
1. Extract the entire ZIP into one folder.
2. Keep index.html, apps, and assets together.
3. Open index.html in Chrome or Edge.
4. Do not move or rename the apps or assets folders.

ONLINE / GOOGLE SITES USE
The complete folder must be hosted together on an HTTPS static host (for example, a school-approved web host, GitHub Pages, or Netlify). Upload the full folder structure, not just index.html. Then embed the hosted index.html URL in Google Sites.
Relative paths such as apps/g7.html and assets/booklet_page_001.jpg must remain unchanged.

IMPORTANT
- This optimization does not connect or alter Google Sheets saving. The learning hub's existing content is preserved; the separate student progress backend must be configured and connected separately.
- If you later replace an app or booklet page, keep its filename/path stable.
