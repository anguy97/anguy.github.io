# Natalie — Jekyll / GitHub Pages site

A responsive one-page portfolio starter for `@natalie.the.emcee`.

## Before publishing
1. Open `index.html` and replace the sample biography with Natalie's approved bio.
2. Edit the service descriptions so they accurately describe what Natalie offers.
3. Replace the three gallery placeholders with approved event photos.
4. Add confirmed booking contact details if desired. The current contact buttons link to Instagram.

## Preview locally
Install Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

Open the local address printed by Jekyll (usually `http://127.0.0.1:4000`).

## Publish with GitHub Pages
1. Create a GitHub repository named `YOUR-USERNAME.github.io` for a user site, or use any repository name for a project site.
2. Upload the contents of this folder to the repository's root.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to finish building and open the published URL.

For a project site, set `baseurl: "/REPOSITORY-NAME"` in `_config.yml`. For a user site, leave `baseurl` blank.

## Customization
- Main page content: `index.html`
- Global layout and navigation: `_layouts/default.html`
- Colors, typography, responsive styling: `assets/css/style.css`
- Site title and description: `_config.yml`

The design uses Google Fonts (DM Sans and Playfair Display). If you prefer no external font requests, remove the Google Fonts link from `_layouts/default.html` and use the fallback fonts in the stylesheet.
