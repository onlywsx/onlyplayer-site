# OnlyPlayer — public site

Static pages for the OnlyPlayer macOS app. Deployed with GitHub Pages.

| Page | URL |
|---|---|
| Landing | https://onlywsx.github.io/onlyplayer-site/ |
| Privacy policy | https://onlywsx.github.io/onlyplayer-site/privacy.html |
| Support | https://onlywsx.github.io/onlyplayer-site/support.html |

These two URLs are submitted to App Store Connect and opened from the app's
`OnlyPlayer → Privacy Policy` menu item (`OnlyPlayer/Support/AppLinks.swift`).
If a page moves, both places must be updated together.

## Structure

```
index.html      landing page
privacy.html    full privacy policy
support.html    FAQ + contact
styles.css      shared stylesheet
assets/         icon + real window screenshots
```

Everything is static — no build step, no external fonts, no analytics, no
cookies. Open `index.html` directly in a browser to preview.

## Deploy

Push to `main`. GitHub Pages serves from the repository root.

```sh
git add . && git commit -m "..." && git push
```

Live within a minute or two.

## Keeping the policy in sync

The canonical text lives in the app repository at
`docs/PRIVACY.md`. When it changes, update `privacy.html` here in the same
commit range and bump the "Last updated" date in both.

## Screenshots

`assets/*.jpg` are real `screencapture -l <windowID>` grabs of the shipping
build, downscaled to 1600px wide. No mockups, no composited UI. The footage is
Mixkit free-licence material, so there is no third-party copyright in any
App Store or marketing image.
