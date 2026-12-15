# CLAUDE.md: Scratch Cafe

Source of truth for Claude Code and the R.I.V.A. Scratch Cafe project. Update this file whenever a decision changes the stack, hosting, or service rules.

## Project

- Ordering site and PWA for the **Pioneer Valley High School (PVHS) professional culinary program**, directed by **Ms. Montanez**.
- Built and maintained by **Mr. Silva** (CreativeSilva).
- Most customers are **staff ordering from phones**. Test at phone width first.

## Addresses

- **Live:** https://cafe.schoolflo.org (custom domain on this repo, DNS CNAME at GoDaddy)
- **Old:** https://creativesilva.github.io/scratch-cafe/ redirects to the live address
- **Repo:** https://github.com/creativesilva/scratch-cafe, branch `main`
- **Local copy:** `~/RIVA_CODE/scratch-cafe` on RIVA's MacBook Air

## Sign-in and data

- **Firebase project:** `scratch-cafe` (Blaze plan, linked to My Billing Account, RIVA Monthly budget alert). Database in us-west2, locked by `firebase/firestore.rules`.
- **Staff sign in with Google** using their @smjuhsd.org account (`signin.html`). Email-link sign-in was dropped because the district filter blocks it.
- **Who can order:** all PVHS certificated and classified staff on the `allowlist` collection (312). The list lives only in Firebase, never in the repo.
- **Admins** (`admins` collection): pvscratchcafe@gmail.com, csilva@smjuhsd.org, creativesilva1@gmail.com.
- Auth emails send from schoolflo.org (SPF and DKIM records at GoDaddy).

## Stack

- Static HTML, CSS, and vanilla JS. **No frameworks or build tools** unless Mr. Silva asks.
- Fonts: Inter and Cinzel (Google Fonts).
- Order email: **EmailJS** browser SDK (jsDelivr), sends to the cafe Gmail inbox.
- Hosting: **GitHub Pages**. Every push to `main` deploys live through `.github/workflows/deploy.yml`.
- `render.yaml` is a leftover from an earlier Render setup and is not used.

## Files

| File | Purpose |
|---|---|
| `index.html` | Home: hero slider, about, service hours, footer |
| `menu.html` | Menu data (`MENU` array), item options, cart drawer, order submit |
| `support.html` | Support the program, Instagram follow |
| `admin.html` | Staff page to edit service hours (see Known issues) |
| `manifest.webmanifest` | PWA name, icons, start address, shortcuts |
| `sw.js` | Service worker: precache list and network-first fetch |
| `images/` | All images, logos, icons, and the share preview image |
| `images/menu/` | Menu item photos (full and `-sm` card size) and the logo placeholder |

## PWA rules

- All paths in `manifest.webmanifest` and `sw.js` are **relative** (no leading slash), so the app works at any address.
- **Bump `CACHE_NAME` in `sw.js`** whenever a cached file changes.
- After moving to a new address, confirm the installed app opens, and that the old address redirects.

## Brand

- Teal `#007474`, orange accent, Inter body, Cinzel display.
- Clean, modern glass cards.

## Writing rules for site copy

- **Never use em dashes.** Use commas, periods, or sentence breaks.
- Use the **Oxford comma**.
- Never write "shoot," "shooting," "shot," or "shots." Use capture, photo, image, or session.
- **No student names or personal data** in the repo, the site, or project docs.
  - Exception: menu photo credits use first name and last initial only ("Photo by Maria S."). All credited students have media approval (confirmed by Mr. Silva 2026-12-15).

## Content ownership

- **Menu items, prices, and service rules belong to Ms. Montanez.** Ask before changing them.
- Product photos come from Mr. Silva's and Mrs. Garcia's photo classes. **Host images inside this repo**, never on outside image hosts.

## Service rules (as currently on the site)

- Service days: Tuesday through Thursday.
- Delivery window: 1st and 2nd period only.
- Order deadline shown on the home page: before 8:00 AM same day.
- Order form: name, delivery location, and delivery date are required. The date picker starts at tomorrow.
- Payment: check payable to Scratch Cafe, or cash on delivery.
- Menu categories: beverages, food, and baked goods.

## Workflow

1. Pull `main` before any code work.
2. Make the change and test at phone width.
3. Show Mr. Silva the change and get a yes.
4. Push to `main`. It goes live in about a minute.

## Known issues and backlog

- **Admin hours are saved only in the admin's own browser** (localStorage). Customers never see the edits. Needs a shared store.
- **Admin password is in the page source** and visible to anyone. To be replaced by the Google-only admin dashboard.
- **Order deadline conflict:** the home page says same day before 8:00 AM, but the date picker blocks same day orders. Confirm the rule with Ms. Montanez.
- Date picker minimum uses UTC, so in the late afternoon it can skip a day.
- Em dashes remain in the app name, footers, and error messages.
- The Latte description uses a word from the banned list. Ask Ms. Montanez before rewording.
- `.claude/settings.local.json` is committed and should be removed from the repo.

## Move to cafe.schoolflo.org (done 2026-12-14)

1. DNS: add a CNAME record, `cafe` pointing to `creativesilva.github.io`.
2. Repo settings, Pages: set custom domain to `cafe.schoolflo.org`, then turn on Enforce HTTPS.
3. GitHub then redirects the old github.io address automatically.
4. Update share preview links (`og:url`, `og:image`, `twitter:image` in `index.html`) to the new address.
5. Check the installed app, offline load, and order email on a phone.
