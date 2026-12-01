# Deployment Guide — GitHub Pages (`oscarbit.github.io`)

This guide walks through deploying your interactive profile to **GitHub Pages** for free with automatic HTTPS, plus the official platform limits to keep in mind.

---

## Option A: Deploy via GitHub Web UI (Fastest, 3 Minutes)

1. Sign in to [github.com/oscarbit](https://github.com/oscarbit) and click **New repository**.
2. Name the repository exactly **`oscarbit.github.io`** (must match your GitHub username) and set visibility to **Public** (required for GitHub Free).
3. Click **Add file → Upload files**, drag and drop all unzipped files (`index.html`, `.nojekyll`, `README.md`, and the `docs/` folder), and commit to `main`.
4. Open **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
   - Click **Save** and enable **Enforce HTTPS**.
5. Wait 1–2 minutes and open `https://oscarbit.github.io`.

---

## Option B: Deploy via Git CLI

```bash
# 1. Unzip the downloaded archive and enter the folder
unzip oscarbit-github-pages-repo.zip -d oscarbit.github.io
cd oscarbit.github.io

# 2. Initialize Git and push to GitHub
git init -b main
git add .
git commit -m "feat: initial bilingual portfolio with Game of Life and AI governance"
git remote add origin https://github.com/oscarbit/oscarbit.github.io.git
git push -u origin main
```

---

## GitHub Pages Official Usage Limits

According to [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits):

| Resource | Limit | Your Portfolio Status |
| :--- | :--- | :--- |
| **User site count** | 1 user site per GitHub account (`<username>.github.io`) | Uses your primary `oscarbit.github.io` slot |
| **Source repository size** | Recommended max **1 GB** | ~0.2 MB (< 0.02% of limit) |
| **Published site size** | Hard max **1 GB** | ~0.2 MB |
| **Monthly bandwidth** | Soft limit **100 GB / month** | Supports tens of thousands of recruiter visits/month |
| **Builds per hour** | Soft limit **10 builds / hour** (waived with custom GitHub Actions) | Well within normal editing cadence |
| **Deployment timeout** | **10 minutes** max per deploy | Deploys in < 30 seconds (`.nojekyll` skips Jekyll) |
| **Server-side execution** | Static files only (HTML, CSS, JS) | 100% client-side; zero backend dependencies |

---

## Updating Your Profile Later

- **Text, roles, or projects:** Edit the `experiences`, `projects`, `aiPractices`, or `i18n` JavaScript objects inside `index.html`, commit, and push—GitHub Pages redeploys automatically.
- **Custom domain (optional):** If you later buy a domain (e.g., `oscarbolanos.dev`), configure it under **Settings → Pages → Custom domain** with DNS `A` / `CNAME` records.
