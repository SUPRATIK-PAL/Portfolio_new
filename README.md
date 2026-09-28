# Supratik Pal — Portfolio

Static, single-file portfolio (HTML + CSS + vanilla JS). No build step, no dependencies.

## Structure

```
portfolio/
├── index.html    # the whole site
├── vercel.json   # Vercel config (clean URLs + basic headers)
├── .gitignore
└── README.md
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy to Vercel

1. Push this repo to GitHub.
2. Go to https://vercel.com/new and import the repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Click **Deploy**.

Every push to `main` redeploys automatically.

## Editing

- Content lives in the HTML sections: Experience, Skills, Achievements & education, Contact.
- Colours for both themes are CSS variables at the top of the `<style>` block (`:root` = dark, `:root[data-theme="light"]` = light).
