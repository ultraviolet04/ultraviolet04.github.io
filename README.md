# Wanxin Zhu — Personal Website

Personal CV website, built from a single HTML file. Publishes to GitHub Pages.

## File structure

```
site/
├── index.html          ← the whole site (HTML + CSS inline)
├── .nojekyll           ← tells GitHub Pages not to run Jekyll
└── assets/
    └── headshot.jpg    ← portrait photo
```

Total size: ~80 KB. No build step, no dependencies.

## How to publish

**Method A — drag and drop (no Git installed)**

1. Go to <https://github.com> and sign in.
2. Click the **+** (top right) → **New repository**.
3. Name it `wanxinzhu.github.io` (or any name).
4. Under *Initialize this repository with*, tick **Add a README file**. Click **Create repository**.
5. On the new repo page, click **Add file** → **Upload files**.
6. Open the `site` folder on your computer and drag `index.html`, `.nojekyll` and the `assets` folder into the upload box.
   - ⚠️ `.nojekyll` is hidden on Windows — press **Ctrl+H** in the file picker, or drag the whole `site` folder's contents at once.
7. Scroll down, click **Commit changes** (green button).
8. Go to **Settings** → **Pages** (left sidebar).
9. Under *Build and deployment* → *Source*, choose **Deploy from a branch**.
   - Branch: **main**, folder: **/ (root)**.
10. Click **Save**. Wait 1–2 minutes, then visit:
    `https://<your-username>.github.io/<repo-name>/`

**Method B — terminal**

```bash
cd site
git init
git add .
git commit -m "Personal website"
git branch -M main
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
```

Then enable Pages in Settings as in step 8 above.

## Custom domain

Settings → Pages → *Custom domain* → enter your domain → Save.
Add these DNS records with your domain registrar:

| Type | Name | Value |
|---|---|---|
| CNAME | `www` | `<your-username>.github.io` |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

## Editing content

Open `index.html` in any text editor and edit the text directly, then push again.
Key places:
- Name & tagline — the `.hero` block
- Sections — `<section id="education">`, `experience`, `projects`, `campus`, `additional`
- Colours — the `:root` block at the top of the `<style>` tag

## Notes

- Fonts load from Google Fonts; they need an internet connection. If you want the site fully offline, download the font files into `assets/` and point `@font-face` at them.
- The portrait is compressed to 825×1100 @ quality 84 (64 KB).
