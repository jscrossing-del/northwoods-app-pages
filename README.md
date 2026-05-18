# northwoods-app-pages

Static HTML support site for Northwoods iOS apps. Deployed via GitHub Pages.

**Live URL:** https://jscrossing-del.github.io/northwoods-app-pages/

## Structure

```
northwoods-app-pages/
├── index.html                  Root landing page — lists all apps
├── shared/
│   ├── styles.css              Single stylesheet used by every page
│   └── footer.html             Footer snippet (reference only — see note below)
├── trial-tracker/
│   ├── index.html              App landing page
│   ├── privacy.html            Privacy policy
│   ├── terms.html              Terms of service
│   └── support.html            Support + FAQ
└── toast-hero/
    ├── index.html              App landing page
    ├── privacy.html            Privacy policy
    ├── terms.html              Terms of service
    └── support.html            Support + FAQ
```

## Footer note

`shared/footer.html` is a reference snippet. GitHub Pages serves static files
with no server-side includes, so the footer HTML is copied inline into each
page's `<footer>` element. If you later enable Jekyll (see below), you can
replace inline footers with `{% include footer.html %}`.

## Adding app icons

Replace the "App Icon" placeholder `<div>` elements in each `index.html` with
an `<img>` tag pointing to your actual icon file, e.g.:

```html
<img src="../shared/icons/trial-tracker.png" alt="Trial Tracker icon"
     width="96" height="96" style="border-radius:22px;">
```

Store icon files in `shared/icons/` and commit them to the repo.

## Updating App Store links

Search for `coming-soon-badge` in each app `index.html` and replace with:

```html
<a href="https://apps.apple.com/app/idXXXXXXXXX" class="cta-button">
  Download on the App Store
</a>
```

## Enabling Jekyll (optional)

Adding a `_config.yml` file at the repo root tells GitHub Pages to run Jekyll,
which enables `{% include %}` for the shared footer. For now the site is pure
static HTML and needs no build step.

## Deploying

See deployment instructions below or run:

```bash
gh repo create jscrossing-del/northwoods-app-pages --public --source=. --remote=origin --push
```

Then enable GitHub Pages in the repo settings (source: main branch, root `/`).
