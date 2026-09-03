TNJG Website Deployment Files

Upload the CONTENTS of this folder to the existing GitHub repository connected to Vercel.
Do not upload this ZIP file as a single file.

Files included:
- index.html
- about.html
- rise.html
- speaking.html
- resources.html
- shop.html
- book.html
- bulk.html        <-- NEW PAGE. Serves as /bulk (cleanUrls strips the .html).
                       Hosts the bulk order inquiry form. Must be in the ROOT.
- vercel.json      <-- CHANGED. Now contains the /buy -> Amazon redirect.
                       Must be replaced, or /buy will 404.
- rise-cover.png   <-- IMAGE (R.I.S.E. book cover used on shop.html)
                       Must go in the repo ROOT, same level as shop.html.
                       shop.html loads it as src="rise-cover.png", so it
                       will not display if it ends up inside a subfolder.

Update flow:
1. Unzip this folder.
2. Open your existing GitHub repository.
3. Upload these files into the repository root.
4. Allow GitHub to replace the existing files with the same names.
5. Commit changes to the main branch.
6. Vercel will automatically redeploy the connected project.

VERCEL WEB ANALYTICS INCLUDED
- The Vercel Web Analytics script has been inserted into each HTML file before </head>.
- After deployment, visit the live site and refresh the Vercel Analytics dashboard.

THIS RELEASE
- vercel.json  : added a 307 redirect /buy -> https://www.amazon.com/dp/B0HHCY5Z3S
                 (kept cleanUrls, trailingSlash and the existing /index.html rule)
- bulk.html    : NEW. Branded /bulk page hosting the bulk order inquiry form.
- shop.html    : rebuilt from waitlist page to live conversion page.
                 Waitlist form and "Coming August 2026" removed.
                 Now links out to /buy (Amazon) and /bulk.

AFTER DEPLOY, CHECK THESE THREE THINGS
1. https://www.nicolasjones.org/buy   -> should land on the Amazon listing.
2. https://www.nicolasjones.org/bulk  -> should load and the form should submit.
3. Open /shop on a phone -> the "Get the Book on Amazon" button should be
   visible without scrolling.

NOTE
- No updated rise.html file was provided in this latest batch, so this package uses the existing rise.html from the active site files and adds the analytics script to it.
