# Portfolio Deployment Guide

Your portfolio is one static file (`index.html`). There is no build step and no backend,
so it deploys for free almost anywhere.

## 0. Before you deploy
Open `index.html` in a text editor and find this line near the bottom:

    const LINKS = { linkedin:"", emsDemo:"...", sqlDemo:"..." };

Put your LinkedIn profile URL inside `linkedin:""` (the LinkedIn button appears automatically).
Double-click `index.html` to test it locally.

## Option A: GitHub Pages (recommended for a GitHub portfolio)
1. Create a new public repo named `portfolio` (or `<your-username>.github.io` for a root URL).
2. Upload `index.html` to the repo root (or push with git):
       git init
       git add .
       git commit -m "Add portfolio"
       git branch -M main
       git remote add origin https://github.com/<your-username>/portfolio.git
       git push -u origin main
3. In the repo go to Settings > Pages. Under Build and deployment choose
   Source: Deploy from a branch, Branch: main, Folder: / (root). Save.
4. After about a minute your site is live at
   https://<your-username>.github.io/portfolio/

## Option B: Render Static Site (you already use Render)
1. Push the files to a GitHub repo as above.
2. Render dashboard > New > Static Site > connect the repo.
3. Build Command: leave empty. Publish Directory: `.`
4. Click Create Static Site. Your URL will look like https://portfolio-xxxx.onrender.com
   Static sites on Render do not sleep, unlike your backend services.

## Option C: Netlify (fastest, no git needed)
1. Go to https://app.netlify.com/drop
2. Drag the unzipped folder onto the page.
3. Your site is live immediately. Rename it in Site settings > Change site name.

## Option D: Vercel
1. Import the GitHub repo at https://vercel.com/new
2. Framework preset: Other. Leave build and output settings empty. Deploy.

## After deploying
- Add the portfolio URL to your resume (the "My Website" link), your LinkedIn and your GitHub profile.
- Your Render backends on the free plan sleep after inactivity, so the first click on a
  live demo can take about 30 to 60 seconds. Open them once before sharing the link with a recruiter.
- To update the site later, edit `index.html`, commit and push. GitHub Pages, Render and Vercel redeploy automatically.

## Custom domain (optional)
Buy a domain, then add it in the host's settings (Pages > Custom domain, Render > Custom Domains,
Netlify > Domain management) and create the DNS record the host shows you.
