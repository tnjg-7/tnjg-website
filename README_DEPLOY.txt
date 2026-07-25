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
- vercel.json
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

NOTE
- No updated rise.html file was provided in this latest batch, so this package uses the existing rise.html from the active site files and adds the analytics script to it.
