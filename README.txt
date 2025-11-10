Deploy instructions (pick one provider):

1) GitHub Pages
- Create a new GitHub repository and push these files (index.html).
- In repository Settings -> Pages -> Source: select main branch and / (root). Save.
- Your site will be available at https://<your-username>.github.io/<repo-name>/ (may take a minute).

2) Netlify (recommended for simple deploys)
- Go to app.netlify.com -> Sites -> New site from Git -> connect your GitHub and choose the repo; or drag & drop the zip.
- If drag & drop: zip the folder and drop on Netlify Sites page.
- After deploy, you'll get a public URL like https://awesome-site.netlify.app

3) Vercel
- Go to vercel.com -> New Project -> import from GitHub, pick the repo.
- Deploy; you'll get a domain like https://project.vercel.app

Notes:
- This is a static front-end demo (no server). All payments are simulated locally.
- If you want I can guide you step-by-step to deploy to any of these (I can produce exact Git commands or Netlify drag-and-drop steps).
