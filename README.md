# Myles Pasetsky — academic website

A small, responsive academic website written from scratch in plain HTML and CSS; no dependencies, installation, or build step.

## View locally

Open `index.html` in your browser. Or, from this folder, run:

```sh
python3 -m http.server 8000
```

Visit **http://localhost:8000**. Refresh after edits; press **Ctrl+C** in the terminal to stop the server.

## Edit content

- **Biography, contact links, publications:** edit `index.html`.
- **Appearance:** edit `style.css`.
- **Headshot:** replace `images/headshot.jpeg` to update your photo. It appears beside the biography on desktop and below it on mobile.
- **CV:** add your PDF as `files/cv.pdf`, then uncomment the CV link in `index.html`. Replace that file to update it.
- **New paper:** copy a publication `<article>` and place it first. Update the title, authors, venue/status, and available links. Optional thumbnail markup is included in an HTML comment.
- **Projects:** uncomment the Selected Projects section and add real entries to its list, e.g. `<li><a href="YOUR_REPOSITORY_URL">Project name</a> — Brief description.</li>`.

Your headshot is included. The CV and projects are omitted until supplied so the site has no broken assets or placeholder links. The L4DC manuscript is listed as submitted; only add a paper link when it is public and approved for sharing.

## Check changes

There is no build or automated test suite. Open the local preview and check:

1. Text and paper statuses are correct; contact and paper links work.
2. The layout reads well at desktop and narrow mobile widths (try 375px in your browser's responsive view).
3. Tab through the links to check keyboard focus.
4. After adding assets, confirm the headshot and CV open correctly.

## Publish with GitHub Pages

1. Push these files to the `main` branch of `mpasetsky/mpasetsky.github.io`.
2. In the repository's **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/ (root)**, and save.
3. Once the Pages deployment finishes, visit **https://mpasetsky.github.io**.

Future pushes to `main` update the site. No build command or output folder is needed; `.nojekyll` keeps hosting static.

The content requirements are in `WEBSITE_SPEC.md`.

## Compare the Jon Barron template

Open `jon-barron.html` (or visit **http://localhost:8000/jon-barron.html** with the server running). The original homepage remains at `index.html`.

The comparison uses [Jon Barron's actual HTML layout and stylesheet](https://github.com/jonbarron/jonbarron.github.io), adapted to your content. `jon-barron.css` is the downloaded upstream stylesheet; `jon-barron-adaptations.css` handles papers without thumbnails and minor accessibility/content adjustments. It uses Lato from Google Fonts, with system font fallbacks when offline. Compared with the original, it has smaller type, a centered name and contact row, a larger portrait, and tighter spacing. On mobile the portrait appears above the bio.

To make this version the homepage, copy `jon-barron.html` over `index.html` and keep both Jon Barron CSS files. Its footer credits the source template.
