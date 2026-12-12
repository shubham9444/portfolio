# Portfolio deployment guide

This is a static site (no build step, no backend): `index.html` + your résumé PDF.

## Before you deploy
1. Open `index.html` and search for `linkedin.com` – replace with your full LinkedIn profile URL.
2. Keep `Shubham_Vaghela_Resume.pdf` next to `index.html` so the "Download résumé" button works.
3. Open `index.html` by double-clicking it to check it locally.

## Option A – GitHub Pages (free, recommended for a GitHub portfolio)
1. On github.com click New repository. Name it `shubham9444.github.io` (for the URL https://shubham9444.github.io) or any name like `portfolio`.
2. Make it Public, then Create repository.
3. Click "uploading an existing file", drag in `index.html` and the PDF, then Commit changes.
4. Go to Settings > Pages. Under Build and deployment choose Source: Deploy from a branch, Branch: main, folder: / (root). Save.
5. Wait 1-2 minutes. Your site is at https://shubham9444.github.io (or https://shubham9444.github.io/portfolio).

Using Git instead:
```
cd portfolio
git init
git add .
git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/shubham9444/portfolio.git
git push -u origin main
```
Then do step 4 above.

## Option B – Netlify (fastest, drag and drop)
1. Go to app.netlify.com and sign in.
2. Open Sites, drag the whole `portfolio` folder onto the "drop your site folder" area.
3. You get a URL like https://random-name.netlify.app. Rename it in Site configuration > Change site name.

## Option C – Render Static Site (same place as your projects)
1. Push the folder to a GitHub repo (see Option A, Git commands).
2. On render.com choose New > Static Site and connect the repo.
3. Build command: leave empty. Publish directory: `.`
4. Create Static Site. Render gives you a https://your-name.onrender.com URL.

## After deploying
- Add the portfolio URL to your résumé header, GitHub profile README, LinkedIn "Website" field and email signature.
- Free Render backends sleep when idle, so the first open of a project demo can take up to a minute. Mention this to recruiters or open the demos before an interview.

## Updating the site later
Edit `index.html`, then re-upload it (GitHub: Add file > Upload files, or `git add . && git commit -m "update" && git push`). The site refreshes in about a minute.
