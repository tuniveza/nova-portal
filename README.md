<p align="center"><img src="app/icon-192.png" width="96" alt="Nova Portal"></p>

# Nova Portal

**One sign-in for the whole Nova suite.**\
**And a planet for everyone.**\
Part of the [Nova suite](https://github.com/tuniveza/nova-suite) for Novacane Studios.

Sign in once and you're signed in everywhere.\
That means Nova Hub, Nova Index and the admin pages.\
Each member of the team gets a planet, drawn from their id.\
It is their badge and their identity across the suite.\
It is the face of their own part of [Nova Index](https://github.com/tuniveza/nova-index).\
Nova Index is the suite's shared memory.

<p align="center"><img src="docs/media/planets.jpg" width="860" alt="48 generated planets: ringed gas giants, ocean worlds, molten worlds, ice worlds and rocky worlds, each one different"></p>

## What it does

- **Sign in once, everywhere:** with email and password.\
  That gives you a secure session.\
  Nova Hub, Nova Index and the admin pages all trust it.\
  Signing out (from any of them) ends it everywhere at once.
- **Setting up:** the first admin is made with the studio's password.\
  This proves it's you.\
  After that, admins **invite** people with a link, valid for 7 days.\
  Each person chooses their own password.\
  Nobody else ever knows it.
- **Your profile:** your planet, big and animated.\
  Your name, role and "member since" sit with it.\
  You can re-roll your planet, or go back to your original.\
  You can change your name and open your own Nova Index.
- **The crew (admins):** everyone as a planet badge.\
  Each shows their role, status and last sign-in.\
  Invite people, change roles and send fresh invite links.\
  Switch accounts off, which signs them out at once.
- **Roles:**
  - **Admins** see and manage everything.\
    That includes customers' facts and approvals in Nova Index.
  - **Staff** see the studio's memory and their own partition.
- **Nova Club and other native apps** use the same API to sign in.\
  They get an app token instead of a cookie.
- **The badge, on every Nova app:** `<nova-portal-badge>`.\
  It shows your planet, your name and your role.\
  The planet turns, with a halo in its own colour.\
  The halo is blended with the app's theme.\
  It sits in the top bar of Nova Hub and Nova Index.\
  It is in the admin pages too.\
  It is in Nova Agent too.\
  It is also in Nova Notes, Nova Calendar and Nova Observatory.\
  Tap it for your planet up close and its name.\
  It also links to your profile and your Nova Index.
- **The Nova Manual, on every Nova app:** `<nova-manual>`.\
  It sits beside the badge.\
  With no top bar, as on a sign-in screen, it floats in a corner.\
  It opens a panel for every app in the suite.\
  Each has a **Guide** to using it and **How it's built**.\
  Each has its **History** as a timeline.\
  **What's new** shows the last week's changes, and work not saved yet.\
  You can search across all of it.\
  It opens on the app you're in.\
  Press **?** on any Nova app, or add `#nova-manual` to the address.
  - **On Nova Bot's worker** it uses your Portal sign-in.
  - **In Nova Agent and its apps** it shows who Nova Agent works for.\
    It finds that by itself: the studio's first admin.\
    Or whoever pressed **Connect as me**.
  - **On Nova Notes' and Nova Calendar's sites** it needs one step.\
    You **Connect** it once in Nova Portal.\
    That gives the site a read-only token.\
    It holds your name, role and planet, nothing else.

<table><tr>
<td width="50%"><img src="docs/media/profile.jpg" alt="A profile: the animated planet, the name, an admin pill and Open my Nova Index"></td>
<td width="50%"><img src="docs/media/crew.jpg" alt="The crew: everyone as a planet badge with their role and status"></td>
</tr></table>

## The planets

<p align="center"><img src="docs/media/hero.jpg" width="420" alt="A ringed gas giant up close: bands, a storm, rings in front of and behind the sphere"></p>

`planet/` is a pure, deterministic generator.\
First `generatePlanet(seed, theme, overrides?)`.\
Then `renderPlanetSVG(planet, { size, animate })`.\
The same seed and theme always give the same planet.\
So nothing is stored but the seed.

- **Kinds:** banded gas giants and cratered rocky worlds.\
  Ocean worlds with continents, and ice worlds.\
  Molten worlds with glowing cracks, and ringed giants.
- **Details:** each has a palette drawn from the theme's ramps.\
  Each has an atmosphere glow, and clouds or bands.\
  Some have rings, split in front of and behind the planet.\
  Some have up to three moons, an aurora or a storm.
- **A real sphere:** surface detail is projected onto it.\
  It has limb darkening and a terminator shadow.\
  It has a specular highlight.\
  Small badges simplify themselves, and the 512px hero animates.
- **Speed:** 1,000 planets generate and render in about half a second.
- **Themes hold all the art direction.**\
  That means palettes, surfaces, glow, rings and moons.\
  It also means naming and the starfield.\
  The Nova look lives in `planet/themes/nova.js`.\
  The studio's own lore will become a new theme file.\
  The generator doesn't change.\
  A test proves it with a "lore" theme.
- **Porting:** `planet/README.md` documents the draw order.\
  It also documents the exact random number generator.\
  So a Kotlin port, for Nova Club, draws identical planets.

## The API (on Nova Bot's worker)

| | |
|---|---|
| `POST /auth/login` | `{ email, password, client? }`<br>→ a session cookie<br>`client: "app"` → an app token |
| `POST /auth/logout` | ends this session everywhere |
| `GET /auth/me`<br>`GET /auth/status` | who's signed in<br>`{ setupNeeded, signedIn, staff }` |
| `POST /auth/setup` | the first admin<br>(with the studio's password) |
| `GET /auth/invite?token=`<br>`POST /auth/invite/accept` | accepting an invite |
| `GET /staff`<br>`POST /staff`<br>`POST /staff/:id/invite` | the crew (admins)<br>inviting someone (admins)<br>a fresh invite link (admins) |
| `GET /staff/:id`<br>`PATCH /staff/:id` | a profile<br>changing its name, planet, role or status |
| `GET /staff/:id/planet.svg` | the planet badge (`?size=`, `?animate=1`) |
| `GET /staff/:id/index` | that person's Nova Index partition<br>and the studio's shared facts |
| `POST /auth/connect` | `{ return_to }` → a read-only badge token<br>for another Nova suite site |

- **Passwords:** PBKDF2-SHA256, salted, 100,000 rounds.
- **Sessions:** a random token in an httpOnly, Secure cookie.\
  Only its hash is stored, and signing out deletes it.
- **Brute force:** sign-in, setup and invite attempts are rate limited.
- **Cross-site changes:** changes must come from the site itself.

The code is in [nova-bot](https://github.com/tuniveza/nova-bot) under `src/portal/`.

## Where it runs

`https://novacane-worker.novacane-studio.workers.dev/portal/`

This folder is the only real copy.\
Nova Bot copies `app/` to `public/portal/`.\
It copies `planet/` to `src/portal/planet/`.\
It does this on every deploy and local run.\
The script is `scripts/sync-apps.mjs`.

## Project layout

```
app/index.html, portal.js, portal.css   the Portal: setup, sign in, invites, profile, the crew, options
app/manifest.webmanifest, icon*         the installable app and its cosmic "P"
app/badge.js                            the Portal badge every Nova app shows (<nova-portal-badge>)
app/manual.js                           the Nova Manual every Nova app shows (<nova-manual>)
app/manual-data.js                      its pages, made from every app's README and git history (don't edit)
scripts/build-manual.mjs                makes app/manual-data.js, then shares the badge and the manual
scripts/share-badge.mjs                 copies the badge and the manual into Nova Notes, Nova Calendar and Nova Observatory
planet/generator.js                     the planet generator (pure; works in browsers, Workers and Node)
planet/themes/nova.js                   the Nova theme (swap in the studio's lore later)
planet/test.mjs                         determinism, every kind of planet, overrides, themes, well-formed SVG
planet/gallery.html                     48 planets, the hero and badges, for looking at
```

Run `node scripts/build-manual.mjs` after saving new work.\
Run it after changing any app's README too.\
That keeps the manual current.\
Nova Agent serves it straight away.\
Nova Bot's worker includes it on its next deploy.\
Nova Notes, Calendar and Observatory get fresh copies.\
They land in their `js/` folders, to deploy with them.

`node --test planet/test.mjs` runs the planet tests.\
Open `planet/gallery.html` through a local server to see them.

## Part of the Nova suite

[Nova Bot](https://github.com/tuniveza/nova-bot) · [Nova Agent](https://github.com/tuniveza/nova-agent) · [Nova Calendar](https://github.com/tuniveza/nova-calendar) ·\
[Nova Notes](https://github.com/tuniveza/nova-notes) · [Nova Club](https://github.com/tuniveza/nova-club) · [Nova Observatory](https://github.com/tuniveza/nova-observatory) ·\
[Nova Index](https://github.com/tuniveza/nova-index) · **Nova Portal**
