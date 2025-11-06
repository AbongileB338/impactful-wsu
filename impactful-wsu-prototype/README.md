# Impactful WSU — IRP Sustainability & SDGs

A simple prototype for Walter Sisulu University’s **Impactful WSU** page.

It includes:
- Header + hero
- SDG tile grid (filter)
- Story curation demo (newsletter items tagged to SDGs + directorate)
- Three bottom windows: **Quality**, **Institutional Research & Planning**, **Academic Planning**

## 1) Quick start (local)
Open `index.html` in a browser.

## 2) Host on GitHub Pages (shareable link)
1. Create a GitHub repository, e.g. `impactful-wsu`.
2. Upload these files (or push via git).
3. In the repo: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main** (or `master`) / root (`/`)
4. Save. Your site will be live at: `https://<your-username>.github.io/impactful-wsu/`

## 3) Git commands (optional)
```bash
git init
git add .
git commit -m "Initial commit: Impactful WSU prototype"
git branch -M main
git remote add origin https://github.com/<your-username>/impactful-wsu.git
git push -u origin main
```

## 4) Data wiring
Replace the `STORIES` array in `index.html` with real newsletter data from your CMS:
```js
{
  "title": "My newsletter item",
  "summary": "Short teaser text.",
  "sdgs": ["SDG3","SDG4"],
  "directorate": "IRP"
}
```

## License
MIT
