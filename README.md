# Mother Engine website

Files: `index.html` (home page), `privacy.html` (privacy policy), `favicon.svg`, and the `img` folder.
Only website files go in this repository. Never put app code here.

The home page leads with what Mother Engine is: real-time intelligence for the physical world, with Nora as its voice. Room checks appear as one example, beside Live View, Measure, jobs, refills, goals and the places it works today, next and later.

## 1. Settings (bottom of `index.html`)

- `formLink`: the link to the Google Form (Send → link icon → Shorten URL → Copy). Sign-ups land in a Google Sheet. **Or**
- `formEndpoint`: a Formspree form address (`https://formspree.io/f/...`). Sign-ups arrive by email.
- `contactEmail`: already set to `hello@motherengine.app` here and in `privacy.html`.
- `facebook`: your Mother Engine Facebook Page link, once it exists.

## 2. Put it online with GitHub Pages (free)

1. Repository: `motherengine-site`, **Public**, with these files at the top level.
2. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main** and **/ (root)**. Click **Save**.
3. After a minute or two the site is live at `https://lemarsien7-ghb.github.io/motherengine-site/`.

## 3. Use motherengine.app

A .app address only opens over HTTPS, so the site won't load at motherengine.app until GitHub has issued its certificate (step 4). That can take up to a day after DNS is set.

1. In GitHub, go to **Settings → Pages → Custom domain**, type `motherengine.app`, and click **Save**. Do this before changing DNS.
2. At Porkbun → **DNS**, delete only the parking records (the A / ALIAS / CNAME records that point to Porkbun's parking page). **Keep the MX and TXT records**: they make hello@motherengine.app forwarding work.
3. Add these records:

   | Type | Host | Answer |
   | --- | --- | --- |
   | A | (blank) | 185.199.108.153 |
   | A | (blank) | 185.199.109.153 |
   | A | (blank) | 185.199.110.153 |
   | A | (blank) | 185.199.111.153 |
   | CNAME | www | lemarsien7-ghb.github.io |

4. When GitHub shows the domain is working, tick **Enforce HTTPS**.

Link previews already use `https://motherengine.app/img/share.jpg`.

## 4. Where to use it

- Google Play Console → **Policy → App content → Privacy policy**: `https://motherengine.app/privacy.html`
- Posts, BetaList and your Play listing: link to `https://motherengine.app/#pilot`
- Google for Startups Cloud (Start tier) and AWS Activate Founders ask for a company website and domain.
