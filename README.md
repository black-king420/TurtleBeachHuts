# Turtle Beach Huts Karachi — Website

Luxury beach-hut rental marketing site, built around the TBHK logo (sunset orange, island teal, sun gold, warm sand). This build adds real Firebase Authentication + Firestore wiring, a modernized navbar/footer sitewide, and a full admin dashboard with Excel export.

## What's in this build

**Public site**
- `index.html` — splash screen, routes to `auth.html` (new visitor) or `home.html` (returning, signed-in visitor)
- `auth.html` — Sign in / Register / Forgot password, glassmorphism UI, password strength meter, show/hide password, Google / Facebook / Guest sign-in. Works in **demo mode** out of the box; switches to real Firebase the moment you add project keys (see below) — nothing else to change.
- `home.html` — hero, quick-booking bar, features, gallery preview, packages preview, testimonials, FAQ, newsletter
- `beach-hut.html` — specs, amenities, house rules, pricing
- `gallery.html` — filterable masonry gallery with lightbox
- `packages.html` — all 9 package cards
- `booking.html` — booking form + live calendar (FullCalendar), booked dates now sync in real time from Firestore (or localStorage in demo mode)
- `contact.html` — contact form that writes to Firestore `messages` (or localStorage in demo mode)
- `404.html` — not-found page

**Admin**
- `admin.html` — protected dashboard: live stats, bookings table (search/filter/status/delete), messages table, a bookings-by-package chart, and **Export to Excel** buttons (real `.xlsx`, generated client-side with SheetJS)

**Shared code**
- `css/style.css` — full design system: colors, type, buttons, cards, the modernized floating/glass navbar, and the modernized footer (used on every page)
- `css/auth.css`, `css/admin.css` — page-specific styling
- `js/main.js` — nav scroll state, theme toggle, counters, FAQ accordion, toast helper, and the **profile slot** (avatar + dropdown when signed in, "Sign in" link otherwise) rendered on every page
- `js/auth.js` — all sign-in/up/out flows, demo-mode fallback
- `js/data-store.js` — one small data layer used by the booking form, contact form and admin dashboard, so they don't need to know whether Firebase is configured or not
- `js/admin.js` — admin auth guard, tables, chart, Excel export
- `js/firebase-config.js` — Firebase v10 modular SDK setup (see "Going live" below)
- `robots.txt`, `sitemap.xml`, `manifest.json`

Open `index.html` in a browser (ideally via a local server — see "Running it locally" below) and the entire splash → auth → home flow works immediately with **no setup**, using a local demo session + localStorage. Bookings, messages, and newsletter sign-ups are stored locally too, so you can exercise the whole flow — including the admin dashboard — before connecting Firebase.

## Running it locally

Because `js/firebase-config.js` is loaded as an ES module, opening the file directly from disk (`file://…`) will get blocked by some browsers' module CORS rules. Serve the folder instead:

```bash
# any of these work
python3 -m http.server 8000
# or
npx serve .
```

Then open `http://localhost:8000/index.html`.

## Going live with real accounts (Firebase)

1. Create a project at https://console.firebase.google.com
2. Project settings → General → "Your apps" → add a Web app → copy the config object
3. Paste those values into the `firebaseConfig` object at the top of `js/firebase-config.js` (replacing the `REPLACE_ME` placeholders)
4. Authentication → Sign-in method → enable **Email/Password**, **Google**, **Facebook** (optional), and **Anonymous** (used for "Continue as Guest")
5. Firestore Database → Create database (production mode)
6. Paste the security rules from the comment block at the bottom of `js/firebase-config.js` into Firestore → Rules
7. Add your admin email(s) to `ADMIN_EMAILS` near the top of `js/firebase-config.js` — this is what unlocks `/admin.html`, and it's mirrored in the Firestore rules' `isAdmin()` check, so update both together
8. Reload the site — `auth.js`, `main.js`, `data-store.js` and `admin.js` all detect a live Firebase connection automatically and switch off demo mode. Nothing else needs to change.

### User details in Firestore

On registration (email/password, Google or Facebook), a document is written to `users/{uid}` with `name`, `email`, `role` and `provider`. Use this collection if you want to look up customer details beyond what's captured on a booking.

## Admin dashboard

Visit `/admin.html`. In demo mode it's open for preview (clearly labelled "Demo mode" in the sidebar). Once Firebase is live, only the emails listed in `ADMIN_EMAILS` can get in — everyone else is signed in but shown an "access restricted" screen, and signed-out visitors are sent to `auth.html`.

From the dashboard you can:
- See booking/message stats and a bookings-by-package chart
- Search and filter bookings, confirm/cancel/delete them
- Read and delete contact messages
- **Export to Excel** — per-table (respects your current search/filter) or "Export all" for a single workbook with both tables as separate sheets

## Wiring notes

- `booking.html`'s calendar shades any date with a non-cancelled booking, live, via `TBHKStore.subscribeBookings`.
- `contact.html` and the newsletter forms (home page hero CTA + every page's footer) write to Firestore `messages` / `newsletter` (or localStorage) the same way.
- The navbar's profile slot (`<span data-profile-slot></span>`) already exists on every page — `main.js` listens for Firebase auth state (or the demo session) and paints either a "Sign in" link or an avatar + dropdown (Bookings, Admin dashboard link for admins, Sign out).

## Assets

Image references use descriptive placeholder filenames (e.g. `images/gallery-sunset-palms.jpg`, `images/package-bbq.jpg`, `images/logo.png`) — drop your real photos into `/images` with matching names.

## Tech used

Bootstrap 5, vanilla ES6, Firebase v10 (modular client SDK, loaded from `gstatic.com` — no build step needed), Swiper, AOS, FullCalendar, Chart.js, SheetJS (xlsx), Font Awesome, Google Fonts (Fraunces + Manrope + IBM Plex Mono).
# TurtleBeachHutsKarachi
# TurtleBeachHutsKarachi


## Huts & Prices (admin-editable catalog)

Admin → **Huts & Prices** lets you change every package's name, price (or a "Custom quote" label), picture
(upload, or paste an image link), ribbon tag, description, order, and where it appears (Featured carousel /
Home packages row), plus the Beach Huts "starting price". Changes appear on Packages, Home, Beach Huts and the
booking dropdown. Data lives in Firestore collection `catalog` (or localStorage in demo mode).

Add this to your Firestore rules so visitors can read it and only admins can edit it:

```
match /catalog/{itemId} {
  allow read: if true;
  allow create, update, delete: if isAdmin();
}
```


## Firebase: config + security rules (project `login-and-signup-75bec`)

Files added at the project root / `firebase/`:

| File | Purpose |
|---|---|
| `js/firebase-config.js` | Web app config, now including `databaseURL` |
| `firebase/firestore.rules` | Rules for Cloud Firestore — **this is what the site actually uses** |
| `firebase/database.rules.json` | Rules for the Realtime Database at `…-default-rtdb.firebaseio.com` (locked down; the site doesn't read it yet) |
| `firebase/firestore.indexes.json` | Empty index file required by the CLI |
| `firebase.json`, `.firebaserc` | CLI config: deploys rules + hosting to project `login-and-signup-75bec` |

Deploy:

```bash
npm i -g firebase-tools
firebase login
firebase deploy --only firestore:rules,database      # rules only
firebase deploy                                      # rules + website hosting
```

Or paste each rules file into Console → Firestore → Rules / Realtime Database → Rules.

**Admin access:** the rules treat a user as admin only if their email is in the list inside the rules file
(currently `ali4@gmail.com`). No email verification step is needed. If you add admins, update
`ADMIN_EMAILS` in `js/firebase-config.js` and the list in both rules files.


## Guests, accounts & booking
- **Continue as Guest** opens the whole website with no login or registration (anonymous session).
- **Booking requires an account.** Guests and signed-out visitors see a "Sign in / Create account" gate on the
  booking page; after signing in they return to the booking form, pre-filled. Members see their own bookings there.
- Register is quick: name + email + password (phone optional). Redirect targets are restricted to same-site pages.
- In the Firebase console enable **Authentication → Sign-in method → Anonymous** (for guests), plus Email/Password
  (and Google/Facebook if you use them). If Anonymous is off, guests still browse — they just have no Firebase session.

## Admin additions
`Packages` (prices) · **Huts** (add hut details + up to 6 photos; the original hut always stays unless you remove it) ·
**Gallery** (add/remove/re-categorise pictures) · **Users** (registered accounts + how many bookings each made) ·
Bookings show which account made them. Huts/gallery are stored in Firestore collections `huts` and `gallery`
(pictures are compressed and stored inside the documents, so keep to a few good photos per hut).

## Admin access (rules)
`firebase/firestore.rules` treats someone as admin if their email is on the allow-list **or** their UID
has a document at `admins/{uid}` (create it by hand in the console). No email verification is required — so create the
admin account (Admin login → First-time setup) right after deploying; once it exists nobody else can register that address.

## Starter huts
The Beach Huts page ships with the original **Classic Beach Hut** plus three starter huts (**Family Hut**, **BBQ Deck Hut**,
**Luxury Hut**) written only from details already on the site. Prices/rooms for the new ones are left blank ("Ask for price")
until you set them in Admin → Huts. If you had already saved huts in Firebase before this update, your saved list is
used as-is — use Admin → Huts → Add hut (or Reset) to bring the starter huts in.

## Admin login
Open **`/admin-login.html`** (also linked as a small "Admin" link in every page footer).
1. **First time:** choose *First-time setup*, enter your name, the admin email (must be listed in `ADMIN_EMAILS` in
   `js/firebase-config.js` and in `firebase/firestore.rules`) and a password. The dashboard opens straight away.
2. **After that:** *Sign in* → dashboard opens. Forgot password? is on the login page.
Anyone not signed in, any guest, and any non-admin account is turned away; signing out returns to the login page.
If Firebase can't load, the dashboard stays locked ("Can't reach the server") instead of opening.

## Troubleshooting: "Missing or insufficient permissions" when saving
That message comes from Firebase, not the website: the security rules **published in your Firebase project** don't accept your
account. Editing `firebase/firestore.rules` on your computer changes nothing until you publish it:
Firebase console → Firestore Database → Rules → paste the whole file → **Publish**.
Then open Admin → **Settings → Run permissions check** (a green tick means saving is allowed). The same help dialog also
appears automatically the moment a save is refused. Alternative to editing the email list: create a document in the
`admins` collection whose ID is your user ID (shown in that dialog and in Settings).

## Adding packages safely
Admin → **Packages → Add package** adds the new package **after** the existing ones; nothing old is touched (use ↑ to move
it up, or **Duplicate** to start from an existing package). The original packages can only disappear if you press
*Remove* on them and confirm, and they then stay removed. Original packages added in future updates appear automatically.

## Home page "Latest updates" carousel
A large photo carousel near the top of the home page shows the **newest 8 pictures from the Gallery** (autoplay, swipe, arrows,
"New" tag on the first 3, links to the gallery). To update it: Admin → **Gallery → Add pictures** (new pictures go to the front
automatically) or **Move to front** on any picture. The first 8 pictures carry a "Home" tag in the admin. No Firebase rules change is needed.

## Security & design update
See **SECURITY.md** for the audit, what was fixed, and the console steps only you can do (publish rules, restrict the API key,
App Check, create the admin account). Libraries are now self-hosted in `/vendor`. New: package search & sort, a live
"your selection" summary on the booking page, redesigned toast notifications, and dark-mode fixes (footer, booking calendar, hut chips).

## Hut booking & the availability calendar
1. **Guest/visitor:** the booking page shows a public calendar for the chosen hut. Days marked **Booked** are confirmed for someone else
   (hatched, with a "Booked" tag); past days are greyed out. Visitors can look without an account; booking requires sign-in.
2. **Member:** chooses a **hut**, a free date (click it on the calendar) and sends the request. It is **Pending** — pending requests do
   not block the day. The member sees their own days on the calendar ("Pending" / "✓ Yours") and in *My bookings*.
3. **Admin:** Bookings (or the booking panel) → **Confirm**. This reserves that hut + day on the public calendar. **Cancel** or **Delete** frees it again.
   A day that is already booked cannot be approved a second time, and the database also refuses a new request for a booked day.
4. **Admin → Calendar:** filter by hut, see approved days (🔒) and **Block a date** by hand for walk-ins, phone bookings or maintenance (Unblock any time).
5. Under the hood: one public record per booked day in the Firestore collection `availability` (id `hutId_YYYY-MM-DD`). It holds **no guest details**.
   **Republish `firebase/firestore.rules`** after updating — the booking and availability rules changed.

## Design update (latest)
- **Bug fixed:** the Home "Welcome" picture, the Home gallery strip and the Contact page map had collapsed to ~0 height (a card hover-stripe rule overrode Bootstrap's aspect-ratio spacer). They render at full size again.
- **Booking confirmation:** ticket-style summary (hut, date, time, guests, package, reference), a 3-step "what happens next", and buttons to message Zeeshan on WhatsApp (details pre-filled), add the day to your calendar (.ics) and print.
- **FAQ:** card accordion with smooth open/close, keyboard support (Tab, Enter/Space) and proper ARIA.
- Home page no longer shows the newsletter box twice; the closed mobile "More" panel is hidden from keyboard/screen readers.
