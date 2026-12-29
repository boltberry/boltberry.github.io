# Boltberry website

Your app company's website: a home page showing all your apps, a privacy policy for each app, and the
`app-ads.txt` file AdMob needs. Everything is plain files, so it can be hosted for free.

## What's in the folder
| File | What it is |
|---|---|
| `index.html` | Home page: hero, the 12 apps, About, Contact |
| `styles.css` | The look (Boltberry pink, purple and gold) |
| `privacy/mailzapnow.html` | MailZapNow privacy policy |
| `privacy/cowboy-scaffolder.html` | Cowboy Scaffolder privacy policy |
| `privacy/cowboy-scaffolder-top-out.html` | Top Out privacy policy |
| `privacy/sock-monster-laundromat.html` | Sock Monster Laundromat privacy policy |
| `privacy/suitcase-stories.html` | Suitcase Stories privacy policy |
| `privacy/kettle-cove.html` | Kettle Cove privacy policy |
| `privacy/keeper-of-the-light.html` | Keeper of the Light privacy policy |
| `privacy/pigeon-post-rush.html` | Pigeon Post Rush privacy policy (written for a game children may play) |
| `privacy/sumo-hamsters.html` | Sumo Hamsters privacy policy (written for a game children may play) |
| `privacy/toddler-tornado.html` | Toddler Tornado privacy policy (written for a game children may play) |
| `privacy/conga-crashers.html` | Conga Crashers privacy policy (written for a game children may play) |
| `privacy/the-other-side-of-the-glass.html` | The Other Side of the Glass privacy policy (written for a game children may play) |
| `app-ads.txt` | Tells AdMob your apps' ads are really yours (publisher `pub-5605973139333455`) |
| `404.html`, `robots.txt` | "Page not found" page and search-engine settings |
| `img/` | Logo, app icons and screenshots |

## Putting it online (free, about 15 minutes)
1. **Buy the domain** (for example boltberry.com) in your own name. Check the yearly *renewal* price, not just year one.
2. Make a free **Cloudflare** account at dash.cloudflare.com.
3. **Workers & Pages > Create > Pages > Upload assets**, name the project `boltberry`, and drag in **the contents of this folder**.
   You get a free address like `boltberry.pages.dev` straight away.
4. In the Pages project: **Custom domains > Set up a domain** and enter your domain. Follow the steps to point it at Cloudflare.
5. **Email:** the contact address is your Proton Mail inbox, so no email forwarding is needed.
   The website uses `supportboltberry@proton.me` as its contact address. To change it, edit
   `index.html` and the three privacy pages (search for `supportboltberry@proton.me`).

## Then tell Google about it
- **Google Play Console** (for each app): Store presence > Store settings: set **Website** to your domain, and set
  **Privacy policy** (App content > Privacy policy) to that app's page, for example `https://boltberry.com/privacy/cowboy-scaffolder.html`.
- **AdMob:** Apps > View all apps > app-ads.txt tab. Once your Play listing shows your website, AdMob checks
  `https://yourdomain/app-ads.txt` by itself (it can take up to 24 hours).

## When an app goes live on Google Play
On `index.html`, replace that app's grey **"Coming soon to Google Play"** badge with a link to its Play Store page.
