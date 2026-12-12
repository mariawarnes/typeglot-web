# Typeglot website

The promotional site for Typeglot (formerly Language Keyboard), a translator keyboard for Android that turns everyday chats into practice: you type in the language you're learning and your messages arrive translated into your own.

It is one static page with no build step:

- `index.html`: the whole landing page (HTML, CSS and a small script for the cycling languages, keyboard picker, demo video, pause control, sticky mobile bar and copy-link button)
- `privacy.html`: how the app handles data, served at `/privacy`
- `media/`: the demo video (the demo part of the 9:16 promo, without the title and end cards) as MP4 and WebM at 720×1280, plus its poster frame
- `CNAME`: tells GitHub Pages to serve the site at typeglot.app
- `confirmed.html`: where people land after confirming their waitlist email (not indexed)
- `404.html`: the not-found page
- `robots.txt` and `sitemap.xml`: for search engines, pointing at https://typeglot.app/
- `img/og-image.jpg`: the 1200×630 image used when the link is shared
- `img/`: the app's screenshots, resized to WebP, plus the app icon at 192 and 512 px and a favicon

## Run it locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## Publish with GitHub Pages

Settings → Pages → Build and deployment → Deploy from a branch, then pick the branch and `/ (root)`. The empty `.nojekyll` file tells Pages to serve the files as they are.

The page's canonical URL, social tags, sitemap and structured data all use `https://typeglot.app/`. The `CNAME` file for that domain is already in the repo, so point the domain's DNS at GitHub Pages before turning Pages on; otherwise the github.io address redirects to a domain that doesn't resolve yet. If you use a different domain, search the repo for `typeglot.app` and replace it.

## Content rules

The copy follows the promo brief. In short, the site offers a free trial without stating its length or the price after it, doesn't say the app is on Google Play, that an iPhone version exists, or that it is open source, and it has no ratings, user numbers or testimonials. Privacy claims mention the optional online grammar check (off by default), which sends the practice text to LanguageTool.

## Updating screenshots

Screenshots come from the app's `PromoScreenshotTest`. Each build publishes them as `promo-screenshots.zip` on the latest release. Phone shots are resized to 720 px wide and keyboards to 800 px wide, saved as WebP.

## Still to do outside the code

- **Waitlist (do this before the waitlist goes live):** create a free Buttondown account with the username `typeglot` (buttondown.com). Then:
  - Turn on double opt-in and turn off open and click tracking.
  - Set Settings → Subscribing → Redirects → After confirming to `https://typeglot.app/confirmed`.
  - The form records each person's phone without tags, which are a paid add-on. It sends `android` or `iphone` as the UTM campaign and as a `phone` metadata field. Check which one shows on a subscriber's page in Buttondown, and filter or export by it.
  - If you pick a different username, change `embed-subscribe/typeglot` in `index.html`. Until the account exists, sign-ups go nowhere.
  - The site promises Android testers use the app free while they test. In Play Console → Settings → License testing, add every tester's email. Otherwise the 7-day trial ends partway through the 14-day test and they're charged for real.
  - When Google Play testing opens, export the subscribers whose UTM campaign (or `phone` metadata) is `android` and paste them into the closed test's tester list in Play Console.

- **Search Console:** verify typeglot.app by DNS in Google Search Console (and Bing Webmaster Tools), then submit `https://typeglot.app/sitemap.xml`.
- **Website analytics:** none is installed. If you want visit and download counts without cookies, sign up for a cookieless tool such as Plausible and add its script with outbound-link tracking, so waitlist sign-ups and clicks are counted. Then add a line to the footer and `privacy.html` naming the tool. Keep the app itself free of analytics so its claim stays true.
- **Prices and trial terms:** the page shows $29.99/year, $4.99/month and $49.99 lifetime with a 7-day free trial. Check these, how payment and cancelling work, and the FAQ answer "What happens after the 7 days?" before launch.
