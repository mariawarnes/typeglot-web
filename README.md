# Typeglot website

The promotional site for Typeglot (formerly Language Keyboard), a translator keyboard for Android that turns everyday chats into practice: you type in the language you're learning and your messages arrive translated into your own.

It is one static page with no build step:

- `index.html`: the whole site (HTML, CSS and a small script for the keyboard picker and language list)
- `robots.txt` and `sitemap.xml`: for search engines, pointing at https://typeglot.app/
- `img/`: the app's screenshots, resized to WebP, plus the app icon at 192 and 512 px and a favicon

## Run it locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## Publish with GitHub Pages

Settings → Pages → Build and deployment → Deploy from a branch, then pick the branch and `/ (root)`. The empty `.nojekyll` file tells Pages to serve the files as they are.

The page's canonical URL, social tags, sitemap and structured data all use `https://typeglot.app/`. Once you own that domain, add it under Settings → Pages → Custom domain (GitHub creates the `CNAME` file) and point its DNS at GitHub Pages. If you use a different domain, search the repo for `typeglot.app` and replace it.

## Content rules

The copy follows the promo brief. In short, the site offers a free trial without stating its length or the price after it, doesn't say the app is on Google Play, that an iPhone version exists, or that it is open source, and it has no ratings, user numbers or testimonials. Privacy claims mention the optional online grammar check (off by default), which sends the practice text to LanguageTool.

## Updating screenshots

Screenshots come from the app's `PromoScreenshotTest`. Each build publishes them as `promo-screenshots.zip` on the latest release. Phone shots are resized to 720 px wide and keyboards to 800 px wide, saved as WebP.
