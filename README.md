<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Kikapu Supermarket App

This repository contains everything you need to run and deploy the Kipchimatt Supermarket web application.

View your app in AI Studio: https://ai.studio/apps/ac0fb48b-421e-4368-a20c-9accaf6dde6e

## Run Locally

**Prerequisites:** Node.js (v18+)

1. Install dependencies:
   `npm install`
2. Set `GEMINI_API_KEY` in `.env` or `.env.local`
3. Run the development server:
   `npm run dev`

---

## 🚀 How to Host on GitHub Pages

GitHub Pages cannot run raw TypeScript source files (`.tsx`) directly. It needs the static built output (`dist`).

We have included an automated **GitHub Actions Workflow** (`.github/workflows/deploy.yml`) in this repository.

### Step-by-Step Setup:

1. **Push this repository to GitHub** (if not already done).
2. Go to your GitHub repository in your browser.
3. Click **Settings** (top menu) -> **Pages** (left sidebar).
4. Under **Build and deployment**:
   - Change **Source** from `Deploy from a branch` to **`GitHub Actions`**.
5. Push a commit or go to the **Actions** tab on GitHub and run the **"Deploy to GitHub Pages"** workflow manually.
6. Once completed, your app will be live at:
   `https://<your-username>.github.io/<your-repo-name>/`

---

## ⚡ Alternative Free Hosting (Vercel / Netlify / Render)

### Hosting on Vercel (Recommended, 1-Click)
1. Go to [Vercel.com](https://vercel.com) and sign in with GitHub.
2. Click **Add New** -> **Project**.
3. Import this repository.
4. Framework Preset: **Vite**
5. Build Command: `npm run build`
6. Output Directory: `dist`
7. Click **Deploy**.

### Hosting on Netlify
1. Go to [Netlify.com](https://netlify.com) and connect your GitHub account.
2. Select this repository.
3. Build Command: `npm run build` or `npx vite build`
4. Publish Directory: `dist`
5. Click **Deploy Site**.

