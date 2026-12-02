# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project goal

A personal catalogue of the owner's specimen collection (well over 200 items, and growing). It has two parts:

1. **A private management app** (DB + API + UI) for the owner and their husband. It shows a paged, sortable table, each row with **one** thumbnail photo, and has add/edit/delete. It's hosted on a free **GCP** VM (`deploy/`, Day 14), reachable only from the owner's home IP (every device at home, nothing else). Because the network restriction is the access control, there's no in-app authentication.
2. **A public static site generator.** A service that exports the collection, with **all** photos per specimen, to a static site deployed on **GitHub Pages**.

The main purpose of the public site is **crowd-sourced identification**: the owner shares it with geologists and other specialists and asks for their opinions. So:

- **Do not build automated identification** (no AI, photo recognition or property-matching "identify this" features). The owner has explicitly ruled this out.
- Each specimen should record enough observable data for an expert to judge it from the page: photos plus physical properties.

### Images

- **Private app:** each specimen has **one small thumbnail stored in the database**, just enough to recognize the stone. The app only stores the *file names and order* of the full photos. It doesn't need to keep the photos themselves.
- **Public site:** the full photos live in the GitHub Pages repo. Each specimen gets a gallery or carousel popup of all its photos, with mobile-style dot indicators showing the current position.
- **Upload flow:**
  1. The owner uploads photos in the private app.
  2. The app makes the thumbnail and keeps it.
  3. The app resizes each full photo to web size, removes **EXIF metadata, especially GPS location**, and pushes it to the Pages repo through the GitHub API.
- **Photos are public once uploaded.** They become visible in the public repo straight away, even before the specimen is published. This was accepted for simplicity, because rock photos aren't sensitive.
- **Size limits:** keep published photos resized (about 1600px, a few hundred KB each). GitHub Pages sites are limited to about 1 GB.
- **Visual style:** **Material You / Material Design 3**, readable and modern, even though this is a desktop-first web app. Achieve it by **restyling MUI with a custom theme** (MUI implements Material Design 2). Do not switch to a different component library. See **Theme** under Frontend.

### Publishing

- **Where the site lives:** a **separate public GitHub repo**, [`diantris/rock-collection-page`](https://github.com/diantris/rock-collection-page) (branch `main`, served at <https://diantris.github.io/rock-collection-page/>). It holds the README, the uploaded photos (`photos/{specimenId}/…`) and the generated site (`index.html`, `specimens/{id}/index.html`, `assets/`, `.nojekyll`).
- **This repo is public too.** The `rockuser` / `rockpass` credentials in it are local-dev defaults only. The VM uses a generated database password in its gitignored `deploy/.env`. Never commit real secrets, tokens or the owner's personal data here.
- **How it's triggered:** a **"Publish" button in the private app**. No local scripts are involved.
- **What publish does:** the backend regenerates the whole site (static HTML/CSS/JS, no build step) from the current DB state. It pushes the result as **one commit** to the Pages repo through the GitHub API (the Git Data API: create a tree, then a commit, then update the ref), not one commit per file. Unchanged files are left out, and if nothing changed no commit is made.
- **Repeated publishes:** publishing again replaces the generated pages (pages of specimens that are no longer public are deleted) but leaves the photos and the README alone.
- **GitHub Pages deploys can lag.** GitHub queues a "pages build and deployment" run per commit; usually about a minute, sometimes several. The app says so after publishing.
- **GitHub token:** a fine-grained personal access token scoped to the Pages repo only (permission *Contents: Read and write*; *Metadata: Read-only* is added automatically). Locally it lives in the gitignored root `.env` (`GITHUB_TOKEN=…`, template in `.env.example`), which `docker compose` passes to the API; on the VM it's a separate token in `deploy/.env` (see Deployment). Never commit it, and never ask the owner to paste it into the chat.

### Public site content

- **Choosing fields to publish:** one **global** set of "publish" checkboxes, one per field, chosen in the Publish dialog and remembered. There are **no per-specimen field toggles**: the owner won't click through hundreds of options. In addition, each specimen has a single `published` flag that decides whether it appears at all.
- **Private fields never leak:** price, seller, `privateNotes` and the like must never end up in the export unless their checkbox is ticked.
- **No public comments, but a private message box** (Day 13). Each specimen page can have a message box: up to 300 characters and Send, no account or other fields required. Messages are never published. The owner's Google Apps Script (`scripts/message-box/Code.gs`) saves each one as a row of their Google Sheet. It removes links other than mindat.org ones, keeps email addresses (people may ask for a reply) and drops bot submissions caught by a hidden trap field. Spam limits (the script can't see IP addresses): identical repeats for a stone aren't saved, and at most 5 messages an hour per stone and 100 in all are saved. Dropped messages still get the normal thank-you. The page also counts each browser's sends per stone (`localStorage`); from the 4th it sends nothing and says "I'm still reviewing your previous messages about this stone". The box appears only when the Publish dialog has its address (`publish_settings.message_url`); without one the page keeps the "please mention specimen #…" callout. GitHub-account systems (issues, giscus) were ruled out, because most experts don't have accounts. Other contact still happens outside the site (email, phone, messenger, in person).
- **Specimen IDs:** each specimen's DB id is its public, stable number ("specimen #142") and is shown on every page. There are no physical labels or catalogue numbers yet.

### UX principle

Keep data entry **low-friction**: sensible defaults, few required fields, no long repetitive click-through flows. Only the specimen name is mandatory. Everything else can be filled in later.

### What the collection contains (domain model requirements)

- **Rocks, minerals and cabochons**, including some **man-made** items. Some are kept for sentimental value, for example "Piasek Pustyni", a Polish necklace stone.
- Many specimens are **combinations**: a host mineral with inclusions or associated minerals (for example quartz with garnet inclusions).
- **Classic descriptive data:** luster, hardness, streak, color, transparency, weight, dimensions, and so on.
- **Provenance:** where or from whom it was acquired, the **seller's name** for it (kept separately from the actual identity), locality, and acquisition date.
- **Almost every field is optional.** The UI, API and export must handle missing data gracefully: show "unknown", don't fail validation, and don't drop rows.

## Current state (as of Day 14)

**The collection is seeded:** 363 specimens (#1–#363) were bulk-imported from the owner's photo folders on Day 11, with all 727 photos uploaded. Every component from that import is a TENTATIVE guess made from the folder name, and the owner is refining them in the app. Stones added since continue the numbering (367 on Day 14). **The real data is on the GCP VM** (moved there on Day 14, see Deployment); the database on the owner's PC is a stale test copy without a GitHub token, so nothing can be published from it.

**Already built:**
- the specimen data model (roadmap step 1)
- a REST API for specimens and materials
- a server-paged, server-sorted specimen table with a column picker
- the full add/edit form, the detail view and the Material You theme (roadmap step 2)
- the photo pipeline (roadmap step 3): upload, resize, EXIF/GPS stripping, push to the Pages repo, DB thumbnails, the gallery
- the public site (roadmap step 4): the Publish dialog with the global field checkboxes, and the generated static site
- the "no longer in my collection" (`gone`) flag, and the material type/family rework (Day 11)
- a mindat.org link per specimen, in Notes; on the public page it's in the Notes panel with the description (Day 12)
- "Why it's special" per specimen, under the name everywhere (Day 12)
- pins (pinned stones top the table and the public site) and a default order by name; visitors can re-sort the site; the table's header row stays in view (Day 12)
- a table search box (part of the name or market name, or the number) and recently used places for "Where I got it" (Day 12)
- the GCP VM (roadmap step 5, Day 14): `deploy/`, CI that publishes the images, the plain-files frontend behind Caddy; live at the owner's DuckDNS name

**Not built yet:**
- photo captions in the UI (the column exists, nothing edits it)
- a second lock besides the home-IP firewall rule, alerts when a backup or the VM fails, image tags to roll back to (ideas from the Day 14 review; none agreed yet)

**Agreed roadmap:**
1. ~~New specimen data model~~ (done, Day 7)
2. ~~Full add/edit forms and the Material You restyle~~ (done, Day 7)
3. ~~Thumbnail upload and the photo pipeline~~ (done, Day 8)
4. ~~Static site export with a gallery~~ (done, Day 8)
5. ~~GCP deployment~~ (done, Day 14)

## Architecture

Monorepo with three Docker Compose services (`docker-compose.yml`), plus `scripts/`: hand-run helper scripts that aren't part of the app (the Day 11 bulk import, the resumable photo upload, and the message box's Google Apps Script). They're kept for reuse and for possible write-ups, and are described in `scripts/README.md`. Put new one-off or helper scripts there too, rather than leaving them in a scratch folder.

| Service    | Dir                         | Stack                                                                 | Port |
|------------|-----------------------------|-----------------------------------------------------------------------|------|
| `db`       | –                           | PostgreSQL 18 (`rockdb` / `rockuser` / `rockpass`, local-dev only)    | 5432 |
| `api`      | `rock-collection-backend/`  | Java 25 (LTS), Spring Boot 4.1, Spring Data JPA / Hibernate, Flyway, Maven wrapper | 8080 |
| `frontend` | `rock-collection-frontend/` | Next.js 16 (pages router, `src/pages`) built as plain files (`output: 'export'`), served by Caddy, which also passes `/api/*` to the API; React 19, MUI 9, TypeScript 7, Yarn 1 | 3000 (container 80) |

### Data model (Flyway `V4__Specimen_model.sql`)

**Three levels of naming.** Each specimen has:
- a **name**: what the owner calls it, e.g. "Maw Sit Sit" or "Dalmatian Stone"
- a **market name**: what it was sold as, e.g. "Dalmatian Jasper", or "Fire Agate", which isn't an agate
- a **scientific identity**: its list of components (materials), each tentative or confirmed, e.g. *kosmochlor (host)*, or *peralkaline rock + arfvedsonite + feldspar*

Unknown specimens are the main use case. The owner records measurements and observations, and experts use them to work out what the specimen is.

- **`specimen`:** one physical item. Only `name` is required.
  - **Why it's special** (`why_special`, V11, free text): why the owner got or keeps it, whatever it really is or is worth. They collect stones that remind them of something, and the reasons are often funny. It's important to them (and market names are mostly a joke), so it comes right after the name and before the market name everywhere: the form, the details, the public page, the table columns and the publish checkboxes (publish field `WHY_SPECIAL`, ticked by default). There's also an optional table column.
  - **What it is:** `market_name`, `form` (ROUGH, CRYSTAL, TUMBLED, CABOCHON, SPHERE, POINT, FACETED, CARVED, SLAB, BEAD, JEWELRY, OTHER), `nature` and `treatment_notes`. **Nature** says what kind of thing the piece is and whether it's natural: NATURAL_ / TREATED_ × MINERAL, ROCK, ORGANIC, MINERALOID, plus SYNTHETIC (lab-grown, has a natural counterpart), ARTIFICIAL (no counterpart, e.g. goldstone glass) and UNKNOWN. **"Rock" exists only here**: a rock is a specimen made of several materials.
  - **Identification status** (`identification_status`, V13): UNIDENTIFIED, POSSIBLE_ID ("Possible ID": an idea of what it is, but only speculation), PARTIALLY_IDENTIFIED (more or less known, not fully) or IDENTIFIED. **The owner sets it by hand; it is never worked out from the components** (listing materials, often tentative guesses, doesn't make a stone identified; owner's decision, Day 13). New specimens and all 363 existing ones start as unidentified; a request without it keeps the current value. `identification_rank` is a column Postgres computes from the status (0–3); the table's "Identification" column sorts by it, i.e. by certainty, not alphabetically. Published as its own field (`IDENTIFICATION_STATUS`, ticked by default).
  - **Observed or measured on this piece:** these are the evidence used to identify it, so they stay per specimen even when the material is known.
    - `color` and `secondary_color`; luster, transparency and streak (free text; the full form in step 2 should offer suggestions); cleavage and fracture (two separate fields); crystal habit
    - `hardness_min` / `hardness_max` in Mohs. A single value fills both; a reversed range is swapped.
    - `specific_gravity`
    - `special_properties` and `optical_effects`: `VARCHAR[]` arrays of enum names (`SpecialProperty`, `OpticalEffect`), mapped as `List<String>` with `@JdbcTypeCode(SqlTypes.ARRAY)`
    - `inclusions`: free text labelled **"Unidentified components"**: anything not yet identified, inside, alongside or in the matrix. Identified ones become components.
    - `weight_g`, `length_mm` / `width_mm` / `height_mm`, other observations
  - **Provenance:**
    - `locality` + `country`: where it was (likely) mined
    - `acquisition_type`: the "source" (bought, found, …)
    - `acquired_from` + `acquired_country`: where the owner got it
    - `acquired_year` / `acquired_month` / `acquired_day`: partial dates are allowed, but a full date must exist
    - `price` + `currency`: the currency defaults to PLN when a price is given
  - **Text:** `tags` (`VARCHAR[]`, trimmed, with case-insensitive duplicates removed), `description` (public), `mindat_url` (V9: a link to the stone's mindat.org page, or any other web page, for stones few people know, e.g. zarinite; the API refuses anything but `http(s)://`) and `private_notes` (never exported).
  - **Admin:** `published` (shown on the public site; **defaults to true** when a request leaves it out, and the form's switch starts on), `gone` (V7: no longer in the owner's collection, e.g. given away or sold; defaults to false), `pinned` (V10: shown at the top of the table while it isn't sorted by a column, and first on the public site, which isn't told why; a request without it keeps the current value, since only the table's pin button sets it), `created_at`, `updated_at`.
  - **Gone specimens** keep their number and data, are greyed out in the table with a "Gone" chip, and are **never published, whatever `published` says**. Their `published` value is kept (not switched off), so unmarking one restores it as it was. The owner is told to mark stones gone rather than delete them, so public numbers are never reused; deleting is for mistakes.
- **`material`:** a component specimens are made of, entered once and shared by every specimen made of it. **Materials are never rocks** and must make scientific sense (unakite = epidote + quartz + orthoclase; goldstone = glass + copper; obsidian = volcanic glass).
  - `name`: the scientific name, unique ignoring case
  - `category`: the "type" (MINERAL, MINERALOID, ORGANIC, MAN_MADE)
  - `family`: `MaterialFamily`; each family belongs to one type (`MaterialFamily.category()`, mirrored by `FAMILIES_BY_CATEGORY` in `types.ts`) and a mismatch is a 400. Mineral families follow the Strunz classes (vanadates with phosphates, tungstates with sulfates); mineraloid: volcanic glass, impact glass, amorphous silica, amorphous oxides/hydroxides (limonite, psilomelane); organic: fossil resins/hydrocarbons, biominerals, organic tissue, fauna/flora inclusions; man-made: glass, metals/alloys, polymers/resins, man-made crystals.
  - `mineral_group` (free text, e.g. Feldspar for orthoclase), `crystal_system` (AMORPHOUS = no crystal structure, pre-filled for mineraloids; empty = unknown or not applicable), `formula`, `mindat_url`, and `description` (e.g. mindat's definition)
  - About 100 common materials are seeded (V4, V8 adds the components of the owner's stones). Only well-established classifications are filled in; anything uncertain is left NULL.
- **`specimen_component`:** links a specimen to the materials it consists of, each with a `role` (HOST; INCLUSION, inside the host; ASSOCIATED, grows alongside it; MATRIX, shown as "Matrix component": part of the rock it sits on, which itself only appears in the specimen's name), a `certainty` (CONFIRMED, TENTATIVE, SELLER_CLAIM) and a `position`. Components don't decide whether a specimen counts as identified; its identification status does.
- **`specimen_photo`** (`photo/SpecimenPhoto`): `file_name` (path in the Pages repo, unique, e.g. `photos/142/142-3f9a1c2e.jpg`), `caption`, `position` (0 = cover) and the published `width` / `height`. It refers to the specimen by a plain `specimen_id` column; the `Specimen` entity has no photo collection.
- **`specimen_thumbnail`** (`photo/SpecimenThumbnail`): one 192px square JPEG per specimen (`bytea`) plus `updated_at`, in its own table so specimen queries never load image bytes. It's made from the cover photo.
- V1–V3 are the old rock/group schema, and V4 drops it. V5 adds the photo details (thumbnail `updated_at`, photo `width` / `height`, unique `file_name`). V6 adds `publish_settings`, V7 the `gone` flag, V8 the material types/families and nature values above (removing the rock materials), V9 the specimen `mindat_url` (and ticks its publish field in saved settings), V10 `pinned`, V11 `why_special` (ticked the same way), V12 `publish_settings.message_url`, V13 `identification_status` + `identification_rank` (and ticks its publish field). Never edit a migration that has run anywhere; always add `V{n+1}__*.sql`. (V4 was still edited on Day 7, because it hadn't run anywhere yet.)
- **`publish_settings`** (`publish/PublishSettings`): exactly one row (id 1), created with the defaults on first use: `fields` (`VARCHAR[]` of `PublishField` names), `intro` (front-page text), `message_url` (the message box's address; null for no box), `last_published_at`, `last_commit`.
- **`special_properties` / `optical_effects` hold enum names as text.** Read them through `Specimen.specialPropertyValues()` / `opticalEffectValues()`, which skip a name the enum no longer has, so renaming or removing a value can't break the detail view or publishing.
- **Type in the table comes from the specimen's nature** (`NATURE_TYPE_LABELS`: Mineral, Rock, Organic, Mineraloid, Synthetic, Artificial), since materials can't say "rock". **Family** comes from the primary component (`Specimen.primaryComponent()`: the first HOST component, otherwise the first component); with no components it shows as unknown.

### Backend (`com.rockcollection`, feature packages)

- `specimen/` holds the entities `Specimen` and `SpecimenComponent`, the enums, the repositories, `SpecimenService` and `SpecimenController`, and `SpecimenDto` (records: `Request`, `Summary`, `Detail`, `Component`, `ComponentRequest`).
- `material/` holds `Material`, `MaterialCategory`, the repository, the service, the controller and `MaterialDto`.
- `photo/` holds the photo pipeline:
  - `ImageProcessor` (Thumbnailator): web photos at most 1600px on the long edge (never enlarged), JPEG quality 0.85; thumbnails 192px square, centre-cropped. It applies the EXIF orientation, flattens transparency onto white, and re-encodes from pixels, so **no metadata survives** (EXIF, GPS, camera). Only formats ImageIO reads (JPEG, PNG, GIF, BMP); HEIC is refused with a 400.
    - **Built for a 1 GB VM:** an image far larger than needed is read with subsampling (keeping at least 1.5× the target size), so a 200 MP photo takes about as much memory as a 12 MP one; images over 250 MP (decompression bombs) are refused with a 400 before decoding; and a semaphore lets only **one image be processed at a time** (other uploads wait). Without these, a 48 MP photo or two simultaneous uploads ran a 320 MB heap out of memory.
  - Each upload also pushes a 480px `…-small.jpg` copy next to the full photo (same commit), for app tiles and the public index. `PhotoDto.smallUrl` points at it.
  - `PhotoService`: an upload processes every file first (a bad file fails the whole batch before anything is pushed), then commits them all in **one** commit, then saves the rows. The first photo of a specimen without photos becomes the thumbnail. Reordering so a different photo is first, or deleting the cover, remakes the thumbnail by downloading the new cover back from GitHub. Deleting a specimen also removes its files from the repo (best effort; it logs and carries on if GitHub is down). Random 8-hex file-name suffixes mean names never repeat.
    - **`PhotoService` isn't `@Transactional` at class level**, and `upload` has no transaction at all: processing and the GitHub commit take seconds, and even Spring's non-transactional session scope (`NOT_SUPPORTED`) kept a DB connection for the whole call. With the small pool (4) a few queued uploads then starved the app (measured: 30 s table loads, connection timeouts). Each repository call borrows a connection only for itself. Don't add a transaction around it.
  - `PhotoController` under `/api/specimens/{id}` (see API).
- `publish/` holds the public site:
  - `PublishField`: the global checkboxes, each with a label, a group (the specimen page's section) and a default. A new field that's on by default also needs a migration that adds it to the saved `publish_settings.fields` (as V9 does), or it starts unticked for the owner. The defaults are the identification evidence; source, where-I-got-it, date, price and tags start unticked. Number, name and photos are always published; **private notes aren't a field at all, so they can never be published**.
  - `SiteGenerator`: JMustache templates in `src/main/resources/site/` (`index.mustache`, `specimen.mustache`, the `_head` partial) plus static `site/assets/` (`site.css`, `site.js`, `icon.svg`). The view models only ever contain ticked fields. Mustache escapes HTML; only `http(s)` mindat links become links. Pages use **relative links** (the site lives under `/rock-collection-page/`) and contain **no timestamps**, so unchanged pages are byte-identical and aren't re-committed. Index cards (tiles) show only the cover photo's `-small.jpg` copy, the name and, under a thin divider, "why it's special" (when that field is ticked), all centred; no number or materials (owner's choice, Day 13), though the search still finds them. The header and toolbar are centred over the tiles. `isGenerated(path)` (everything except `photos/` and `README.md`) is what publishing may replace or delete.
  - `SiteLabels`: English labels for enum values. **Keep it in sync with the `*_LABELS` maps in `specimens/types.ts`** (the site uses the short role names, `ROLE_SHORT_LABELS`; `STATUS` matches `IDENTIFICATION_STATUS_LABELS`).
  - `site.css` holds the app's M3 palette as fixed values (light and dark). If `SEED_COLOR` changes, copy the new values from the app's `--mui-palette-*` CSS variables.
  - **Order:** the site lists specimens (and links the pages' previous/next) in the app's default order: pinned first, then by name (`findByPublishedTrueAndGoneFalseOrderByPinnedDescNameAscIdAsc`). The generator keeps the order it's given.
  - The front page counts the stones per identification status ("340 unidentified · 15 possible ID · …", only statuses in use) and the specimen page's Scientific identity panel starts with the status chip and a short note (e.g. "This is what I’d love help with."), then the components. `site.js` adds search, a "Status" filter (All, or one status with its count), a "Sort by" choice ("Featured first" is the owner's order; name, number, newest first) and the gallery's arrows, dots and keys, and sends the message box (`fetch` with `mode: 'no-cors'`, since the Apps Script is on another site and its answer can't be read; arriving is enough), then shows a thank-you. Without JS every card shows, in the owner's order, and the gallery still swipes (CSS scroll-snap); the message box stays hidden, because a plain form post would leave the visitor on the script's bare "ok" page.
  - **Specimen page layout** (Day 13 redesign): on screens ≥ 900px two columns, the photos on the left (square frame, kept in view with `position: sticky`) and the header, panels and callout on the right; on phones one column (header, photos, details). Panels list label/value rows with hairlines between them; components show the name with the role and certainty chips on the right. Previous/next are two cards at the foot.
- **Photos open full screen on the page**, never as a link to the bare image file (that left visitors on a raw JPEG with no way back). Clicking a photo or "View photos full screen" fixes the same gallery over the page (`.is-fullscreen`); "Close full screen", Escape and the browser's or phone's Back button close it (opening pushes a history entry). Works for single-photo specimens too. While open the gallery is a `role="dialog"` and Tab cycles within its buttons. `prefers-reduced-motion` turns off the sliding and the transitions (`site.css` and `site.js`).
  - `PublishService` / `PublishController` (see API).
- `github/` holds `GitHubClient` (Git Data API: ref, commit, recursive tree listing, then tree requests with **text files inline**, then commit and ref update; a big change (a first publish of hundreds of pages) is split into tree requests of at most 200 entries / 256 KB, each built on the last, because GitHub times out with a 422 on one huge request; only binary files need a blob request each, because GitHub allows only about 80 content-creating requests a minute; files whose git blob sha already matches are skipped; deletions of missing files are ignored; `replaceAll(message, files, managed)` makes the managed paths exactly `files`). Right after a commit GitHub can briefly report the old branch head, so a "not a fast forward" refusal is retried up to 4 times on the new head. **Rate limits** (GitHub allows about 80 content-creating requests a minute and **500 an hour**; a photo needs 2, a commit 2–3): a wait of up to 90 s (from `Retry-After`, `x-ratelimit-reset`, or 60 s for a secondary limit) is sat out and the commit continues, reusing blobs already uploaded; a longer one fails with a 503 saying how many minutes to wait. Bulk seeding is limited to roughly 200 photos an hour. `GitHubProperties` (`rockcollection.github.*`) and `GitHubException` (503). Without a token, photo uploads fail with a 503 that names `GITHUB_TOKEN`; everything else works.
- `common/` holds `NotFoundException` (404), `ConflictException` (409) and `PageResponse<T>`.
- `controller/GlobalExceptionHandler` produces the error bodies:
  - validation failures: 400 with `{field: message}`
  - everything else: `{error: message}` with status 400, 403 (missing app header, see below), 404, 409, 413 (upload over 40 MB per file / 400 MB per request) or 503 (GitHub)
- `config/` holds the browser protections. There's no login (the network is the access control), so other web sites open in the owner's browser must not be able to use the API:
  - `WebConfig`: CORS for `/api/**` only from `rockcollection.cors.allowed-origins` (env `CORS_ALLOWED_ORIGINS`, default `http://localhost:3000`). It matters only for `yarn dev`: the Docker frontend and the VM serve the app and `/api` from one address, so the browser never makes a cross-site call.
  - `AppHeaderFilter`: every POST / PUT / PATCH / DELETE under `/api/` must carry `X-Rock-Collection` (any value), or it gets a 403. Browsers send a custom header cross-site only with CORS permission, so this also stops plain form POSTs from other sites (publish, photo upload). `api.ts` sends it; so must any script or `curl` that changes data.
- **Service conventions:**
  - Entities never leave the service layer; controllers only see DTO records.
  - Blank strings are stored as `null`, so they show up as "unknown".
  - Collections use `@BatchSize`, to avoid N+1 queries.
  - `spring.jpa.open-in-view=false`, so lazy data must be read inside `@Transactional` service methods.

### API (all JSON camelCase)

| Method | Path | Notes |
|---|---|---|
| GET | `/api/specimens?page=0&size=25&sort=name&direction=asc&q=jasper` | Returns `PageResponse<Summary>` (`content`, `page`, `size`, `totalElements`, `totalPages`). `size` is capped at 100. Sort keys are listed in `SpecimenService.SORTABLE`. Without `sort` (or with an unknown key) the order is pinned first, then by name. Ties are broken by name, then id. Optional `q` keeps specimens whose name or market name contains it (ignoring case; `%` and `_` are literal) or whose number it is (`142` or `#142`). |
| GET | `/api/specimens/tags` | Every tag in use, for autocomplete |
| GET | `/api/specimens/acquired-from` | Every "where I got it" in use, most recently saved first, each spelling once ignoring case |
| GET | `/api/specimens/{id}` | `Detail`, all fields including private ones |
| POST / PUT | `/api/specimens[/{id}]` | `Request`. Only `name` is required. `components: [{materialId, role?, certainty?}]` replaces the whole list; `role` defaults to HOST and `certainty` to TENTATIVE. |
| PUT | `/api/specimens/{id}/pinned` | Body `{pinned: true}`; 204. Changes nothing else. |
| DELETE | `/api/specimens/{id}` | 204, or 404 if it doesn't exist. Also removes the specimen's photos from the Pages repo. |
| GET | `/api/specimens/{id}/photos` | Photos, cover first: `{id, fileName, url, caption, position, width, height}`. `url` is a raw.githubusercontent.com link, which works as soon as the commit exists. |
| POST | `/api/specimens/{id}/photos` | Multipart, one or more `files` parts. 201 with all photos. 400 for an unreadable image (named in the message), 503 without GitHub. |
| PUT | `/api/specimens/{id}/photos/order` | Body: every photo id once, in the new order; the first becomes the cover. |
| DELETE | `/api/specimens/{id}/photos/{photoId}` | 204; the next photo becomes the cover if needed |
| GET | `/api/specimens/{id}/thumbnail?v=…` | The JPEG thumbnail, 404 if none. With `v` (the summary's `thumbnailVersion`) it's cached as immutable. |
| GET / PUT | `/api/publish/settings` | `{fields: [{key, label, group, included}], intro, messageUrl, lastPublishedAt, siteUrl, publicCount, goneCount, totalCount, gitHubConfigured}`. `publicCount` counts specimens that will actually be published (public and not gone). PUT takes `{fields: [keys], intro, messageUrl}` and replaces all three; an unknown key, or a `messageUrl` that isn't blank or `https://…`, is a 400. |
| POST | `/api/publish/all-specimens` | Marks every specimen public (gone ones still aren't published); returns the settings |
| POST | `/api/publish` | Regenerates and commits the site: `{changed, specimenCount, siteUrl, publishedAt}`. `changed` is false when the site was already up to date. 503 without GitHub. |
| GET/POST/PUT/DELETE | `/api/materials[/{id}]` | Each material carries `specimenCount` (specimens using it; one listing it twice counts once). Returns 409 on a duplicate name, or when deleting a material that's still in use. `mindatUrl` must be blank or `http(s)://…`. |

### Frontend (`rock-collection-frontend/src`)

- `pages/_app.tsx` sets up the MUI `ThemeProvider` and the `AppCacheProvider` from `@mui/material-nextjs/v16-pagesRouter`. `pages/_document.tsx` server-renders the Emotion styles. The theme itself lives in `theme.ts`.
- `pages/index.tsx` renders `App.tsx`, which renders `specimens/SpecimensTable.tsx`. The table does server-side paging and sorting.
- **Table columns** are defined in `specimens/columns.tsx` (`COLUMNS`).
  - Shown by default: #, Photo, Name, Market name, Identification, Type, Family, Where I got it. A browser with a saved column choice from before a column existed doesn't show it until it's ticked in the picker.
  - `ColumnPicker` lets the user choose others. The choice is saved in `localStorage`, per browser.
  - **Widths and wrapping:** every column has a starting `width` in `COLUMNS`, and text and chips (`wrappingChipSx`) wrap within it, so a row grows taller rather than cutting anything off. `ColumnResizer` (a `separator` on each header cell's right edge, "Resize {label} column") changes a column's width by dragging or the arrow keys, and a double-click resets it. The widths are saved in `localStorage` per browser (`loadColumnWidths`). # and Photo are `fixedWidth`. The table uses `table-layout: fixed`, and the actions column takes up any room left over. Header cells carry their own `aria-label`, or the handle's name would become part of the header's name.
  - #, Photo and Name are frozen on the left, and the table scrolls sideways. The page fills the window and only the table scrolls, so the header row (`stickyHeader`) stays in view.
  - **Pins:** the first column is always the pin button ("Pin {name}", `aria-pressed`), outside the column picker. Unsorted, the table shows pinned stones first, then by name; clicking a column sorts by it (ascending, descending, then a third click goes back to the default order).
  - The optional "Scientific identity" column shows materials as chips: filled when confirmed, outlined when tentative.
  - **Search** ("Search specimens", with "Clear search"; Escape clears too): searches on the server 300 ms after typing stops and goes back to page 1; only the latest request's answer is shown.
- **Clicking a row** opens `SpecimenDetailDialog`. It shows every field grouped into sections, and each section lists its unrecorded fields ("Not recorded: …") as a nudge for measurements. Its Edit button opens `SpecimenFormDialog`.
- **`SpecimenFormDialog`** handles both add and edit.
  - Name, "Why it’s special", market name, tags, form, nature and "Identification status" (with a hint saying what the chosen status means) are always visible. Everything else is in collapsible sections (`Accordion`), and each section header shows how many of its fields are filled.
  - Numbers accept decimal commas ("2,65").
  - Luster, transparency, streak, cleavage, fracture and habit offer suggestions from `suggestions.ts`, but free text is still allowed. Hardness has a scratch-test hint.
  - "Where I got it" lists the places already used (`/acquired-from`), latest first, as soon as it's clicked. It's an Autocomplete, so its role is `combobox`, not `textbox`.
  - Typing a material that isn't on the list offers "Add … as a new material", which opens `MaterialFormDialog` pre-filled.
  - **"Add & next"** saves the specimen and resets the form for the next one. It keeps the source, where-I-got-it, date, currency and tags, for batch entry.
  - PUT replaces every field, so the form always sends the full request.
  - Below the sections: "Show on the public site" and "No longer in my collection". While the second is on, the first shows as off and is disabled (its value is kept).
- **Photos:**
  - The Photo column shows the thumbnail (`thumbnailVersion` in the summary; `null` means no photo). Clicking it opens `PhotoGallery` directly, not the details.
  - `PhotoGallery` is the shared viewer: arrows, mobile-style dots (the current one is a wider pill), a counter, left/right keys and swipe, wrapping around. It's always near-black, whatever the colour scheme.
  - `PhotosSection` sits at the top of the detail view: tiles, "Add photos" (button or drag and drop), "Make photo n the cover" and "Delete photo n" (with a confirm).
  - `uploadPhotos` sends a batch in **file-name order** (numbers compared as numbers), so names like `1-front`, `2-back`, `10-macro` set the order and the first becomes the cover, whatever order the browser passed them in.
  - The add form has "Choose photos"; they're uploaded right after the specimen is saved, including with "Add & next". If the upload fails, the specimen stays saved and a warning says to add the photos from its details.
- **Deletions reach the public site only on the next publish** (until then its pages show broken photos), so deleting a photo (`PhotosSection`) or a public specimen (`SpecimensTable`) shows a "publish again" note.
- **`PublishDialog`** (the "Publish" button): the public/total specimen count with "Show all specimens", the field checkboxes grouped by section (each tick is saved straight away), the front-page intro and the "Message box address" (both saved on blur; an address that isn't `https://` shows "Not saved: …" under the field), the last publish time with the site link, and "Publish". Without a token it explains `GITHUB_TOKEN` and disables Publish.
- **Materials** (the toolbar's "Materials" button, Day 13): `MaterialsDialog` lists every material with its classification, formula and how many specimens use it, searchable by name, formula or group, with "Add a material" (pre-filled with the search text). Clicking one opens `MaterialFormDialog` (add and edit in one), which can delete it only while no specimen uses it, after a confirm. An edit shows on every specimen with that material, so the table reloads. The formula field turns typed numbers into subscripts and charges into superscripts when you leave it (`formatFormula`: "CaSO4·2H2O" → "CaSO₄·2H₂O", "Fe2+" → "Fe²⁺"; amounts at the start or after "·" stay). The specimen details show each component's formula.
- `specimens/` also holds `DeleteSpecimenDialog`.
- **Theme (`theme.ts`): Material You / M3.**
  - **Colours:** generated from `SEED_COLOR` by `@material/material-color-utilities` (`SchemeTonalSpot`). Change that one value to re-colour the whole app.
  - **Light and dark mode** follow the OS, using MUI CSS variables with `colorSchemes`.
  - **Extra colour roles:** M3 roles with no slot in MUI's palette (surface containers, outline, …) live under `theme.vars.palette.m3.*`.
  - **Component overrides:** pill buttons, 28px dialogs, 8px chips, tonal accordions.
  - **Typography:** Roboto via `next/font`, with the M3 type scale mapped onto the MUI variants (h4 = headline large, and so on).
- API calls go in `specimens/api.ts`. It reads `NEXT_PUBLIC_API_URL`, which is baked in at build time: the Docker image builds with it empty, so calls go to `/api` on the page's own address (Caddy passes them on); unset (`yarn dev`) it's `http://localhost:8080`. **No server-side Next.js features** (`getServerSideProps`, API routes, `next/image` optimisation, middleware): the app is exported as plain files, and `next build` fails on them. It throws `ApiError`, which carries any field errors. Every non-GET request carries the `X-Rock-Collection` header (see `AppHeaderFilter`).
- Types and enum display labels live in `specimens/types.ts`.
- **MUI 9 removed system props** (`<Stack gap={2}>`, `<Box display="flex">`). Put style values in `sx` instead.
- Playwright tests select elements by role and accessible name. Keep these names stable, or update `test/*.spec.ts` along with them:
  - the heading "Rock Collection"
  - the searchbox "Search specimens" and the button "Clear search"
  - the table's "Pin {name}" buttons, each specimen's name (a button named exactly by the name, which opens the details: rows are clickable, but keyboards and screen readers need a real control) and "Resize {label} column" separators
  - the table "Specimens"
  - the buttons "Add a specimen", "Materials", "Add & next", "Delete {name}" and "Publish"; the dialog "Publish the public site" with the regions "Specimens on the site" and "Fields to publish" (a group per section), "Show all specimens", the intro textbox and the "Message box address" textbox
  - the dialogs "Add a specimen", "Edit #{id}", "#{id} {name}", "Materials" (searchbox "Search materials", one button per material starting with its name), "Add a material" and "Edit {material name}" (buttons "Delete material", then "Delete")
  - the detail sections, which are regions named after their titles (including "Photos")
  - the form switches labelled "Show on the public site" and "No longer in my collection", and the table's "Gone" chip
  - the form's "Identification status" combobox and the table's "Identification" column header button
  - the photo controls: "Photos of {name}" (table photo), the dialog "{name} photos", "Previous photo" / "Next photo", "Photo n" (dots, `aria-current` on the shown one), "Close gallery", "Open photo n", "Make photo n the cover", "Delete photo n", the dialog "Delete this photo?", "Choose photos" and the file inputs labelled "Photo files"
- `test/photos.spec.ts` and `test/publish.spec.ts` **mock every photo and publish endpoint (and image URL) with `page.route`**, because a real upload or publish commits to the public Pages repo (and saving publish settings would overwrite the owner's). Keep it that way; test real uploads by hand and delete the test specimen afterwards, which removes its files.
- The specs import `test` / `expect` from `test/fixtures.ts`, whose `request` fixture adds the `X-Rock-Collection` header to the tests' **direct** API calls only; pages must send it themselves, so a page that forgets it still fails.

## Commands

```sh
# Everything in Docker (needs Docker Desktop running)
docker compose up --build         # broken on the owner's PC since Day 11, see Known issues; there use:
docker build -t rock-collection-api ./rock-collection-backend
docker build -t rock-collection-frontend ./rock-collection-frontend
docker compose up -d --no-build
docker compose up db api          # then run the frontend locally
docker compose up db              # then run backend + frontend locally
docker compose down -v            # also wipe the DB volume

# Backend (from rock-collection-backend/), JDK 25 must be on PATH / JAVA_HOME
./mvnw spring-boot:run            # needs db on localhost:5432
./mvnw test                       # unit + MockMvc tests, plus DatabaseIntegrationTest (needs Docker)
./mvnw test -Dtest=SpecimenServiceTest

# Frontend (from rock-collection-frontend/) — yarn 1 via corepack, not npm
corepack yarn install
corepack yarn dev                 # dev server on :3000
corepack yarn typecheck
corepack yarn build                # plain files in out/ (no `yarn start`: the Docker image serves them)

# Playwright (from rock-collection-frontend/) — needs the full stack running
corepack yarn test:e2e
corepack yarn test:e2e test/api.spec.ts
```

The Playwright tests use `FRONTEND_URL` (default `http://localhost:3000`) and `API_BASE_URL` (default `http://localhost:8080/api`).

**Don't run the e2e tests against a database with the owner's data** (the VM, or the PC's default `docker compose` stack, which holds a copy): they create and delete specimens, which uses up public specimen numbers. Use a throwaway stack instead, without a GitHub token (deleting a specimen removes `photos/{id}/` from the real Pages repo):

```sh
docker run -d --rm --name rocktest-db -e POSTGRES_DB=rockdb -e POSTGRES_USER=rockuser -e POSTGRES_PASSWORD=rockpass -p 5433:5432 postgres:18
# backend (rock-collection-backend/)
GITHUB_TOKEN= SERVER_PORT=8081 SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5433/rockdb CORS_ALLOWED_ORIGINS=http://localhost:3001 ./mvnw spring-boot:run
# frontend (rock-collection-frontend/)
# frontend: the real image, its Caddy passing /api to the test API (`yarn dev` crashed on this machine on Day 11)
docker build -t rock-collection-frontend:test ./rock-collection-frontend
docker run -d --rm --name rocktest-web -e API_UPSTREAM=host.docker.internal:8081 -p 3001:80 rock-collection-frontend:test
FRONTEND_URL=http://localhost:3001 API_BASE_URL=http://localhost:8081/api corepack yarn test:e2e
docker stop rocktest-web rocktest-db
```

In Git Bash, prefix `docker` commands that contain container paths (`/etc/caddy/…`, `/tmp/…`) with `MSYS_NO_PATHCONV=1`, or it rewrites them into Windows paths.

## Deployment (`deploy/`, Day 14)

The private app runs on one free-tier **e2-micro** GCP VM (1 GB RAM, us-east1, Standard network tier). `deploy/README.md` is the owner's step-by-step guide (written for them: Cloud Shell and the console's SSH window, nothing installed locally); keep it in sync with the scripts.

- **CI** (`.github/workflows/ci.yml`): every PR and push runs the backend tests (with Testcontainers), the frontend typecheck and build, and builds both images (checking both Caddyfiles and the VM's compose file). A push to `master` that passes publishes `ghcr.io/diantris/rock-collection-api:latest` and `-frontend:latest` (public packages; no secrets are ever in images). **A merge to master is a deploy.**
- **The VM** has this repo cloned (`~/rock-collection`); cron runs `deploy/update.sh` every 30 minutes: `git pull` (so changes to `deploy/` reach the VM by themselves), pulls the two app images (never Postgres, which is updated by hand), `docker compose up -d`, and prints only when something was recreated (`journalctl -t rock-collection`). Also `duckdns.sh` (keeps `<name>.duckdns.org` on the VM's ephemeral IP) and a nightly `backup.sh` (`pg_dump` to a private Cloud Storage bucket, 30-day lifecycle).
- **`deploy/docker-compose.yml`**: `db` (`postgres:18`, the Debian image like locally, so names sort the same; small buffers), `api`, `frontend` (the same image as locally, started with `/etc/caddy/vm.Caddyfile`: HTTPS for the DuckDNS name through the DuckDNS DNS challenge, since the firewall keeps Let's Encrypt out; HTTP/3 off). Settings and secrets come from `deploy/.env` (gitignored; `setup-vm.sh` creates it from `.env.example` with a generated `POSTGRES_PASSWORD`): `DUCKDNS_DOMAIN`, `DUCKDNS_TOKEN`, `GITHUB_TOKEN`, `BACKUP_BUCKET`.
- **The frontend image** (`rock-collection-frontend/Dockerfile`): Caddy built with the `caddy-dns/duckdns` plugin, the exported app in `/srv`, and `caddy/`: `app.caddy` (shared: `/api/*` to `{$API_UPSTREAM:api:8080}`, everything else from `/srv`, `_next/static` cached as immutable, gzip/zstd), `Caddyfile` (local: plain `:80`) and `vm.Caddyfile`. About 160 MB instead of the old Next.js server's 5 GB image, and ~20–50 MB of RAM instead of ~90.
- **Rehearsed locally on Day 14** with the VM's compose file, locally built images under the registry names and a dump of the real DB: all 13 migrations validated, 363 specimens / 727 photos, port 80 redirects to HTTPS; memory ~330 MB API + ~55 MB Postgres + ~16 MB Caddy.
- **Behind Caddy the API must trust `X-Forwarded-Proto`** (`server.forward-headers-strategy=native`). Inside, requests arrive over plain HTTP, so without it Spring took the `https://<name>.duckdns.org` page for another site and refused every change with 403 "Invalid CORS request" (found on the VM's first day; the local rehearsal was all HTTP). `api.spec.ts` covers it.
- **Access**: the GCP firewall allows ports 80/443 only from the home IP (`rock-collection-web` rule), SSH from the home IP and Google's IAP range. When the home IP changes, the app stops loading at home; the README has the two `gcloud` commands.

## Dev machine notes (owner's Windows PC)

- Temurin JDK 25 is installed via winget at `C:\Program Files\Eclipse Adoptium\jdk-25.*`. There's no global Maven; use `./mvnw`.
- Docker Desktop is installed and needs WSL2. Node 24 is installed, and Yarn runs through `corepack yarn`, because `corepack enable` would need admin rights.

## Known issues / gotchas

- **`DatabaseIntegrationTest` needs Docker running.** It uses Testcontainers with `postgres:18` to run the Flyway migrations, lets Hibernate validate the mappings, and round-trips a fully populated specimen. When Docker is off, `./mvnw test` fails on this class; use `-Dtest='!DatabaseIntegrationTest'` to skip it.
- **`ddl-auto=validate`**: the app refuses to start if the entities and the schema disagree. A new column needs both a migration and the entity field.
- **The naming strategy doesn't split a trailing single capital.** `weightG` maps to `weightg`, not `weight_g`. Give such fields an explicit `@Column(name = ...)`.
- **`next.config.ts` lists `@material/material-color-utilities` in `transpilePackages`.** Version 0.4.0 has an ESM import without a file extension that Node can't resolve during SSR, which made `next build` fail inside Docker. Remove the workaround once upstream fixes it.
- **The API image is tuned for the 1 GB / quarter-CPU GCP VM** (`JAVA_TOOL_OPTIONS` and `MALLOC_ARENA_MAX` in `rock-collection-backend/Dockerfile`; Tomcat threads, Hikari pool and compression in `application.properties`). Measured under those limits: ~210 MB idle, levelling off at ~560 MB under repeated large uploads, ~25 s startup. Keep `-Djdk.nio.maxCachedBufferSize`: without it the JDK keeps a per-thread off-heap buffer as large as the biggest upload read, and memory grew without end.
- **Check the exit code of `docker compose build`.** A failed image build leaves the old container running, so tests silently run against stale code.
- **`docker compose up --build` / `docker compose build` fail on the owner's PC** (Docker Compose v5.6, buildx 0.37, since Day 11). Compose now builds through buildx "bake", which stops with `additional privileges requested: pass "--allow=fs.read=rock-collection-frontend\\Dockerfile"`, a Windows path problem. `COMPOSE_BAKE=false` no longer turns bake off. Build both images with plain `docker build`, tagged with the names Compose uses (`rock-collection-api`, `rock-collection-frontend`, see Commands), then start them with `docker compose up -d --no-build`. Try `docker compose up --build` again after Docker updates.
- **MUI `Dialog` only forwards `aria-labelledby` to the paper** (the element with `role="dialog"`). An `aria-label` on `<Dialog>` lands on the backdrop root, so pass it through `slotProps.paper` (as `PhotoGallery` does).
- **While a dialog is open (or fading out), the rest of the page is `aria-hidden`.** Role queries outside it find nothing, so wait for the dialog to be gone, or use CSS locators.
- **GitHub's API caches unauthenticated reads for about a minute.** A `contents/` lookup can still show a just-deleted file; check the tree of the latest commit instead.
- **Playwright accessible names match substrings** ("Name" also matches "Market name", "Where I got it" also matches "Country (where I got it)"). Use `exact: true` for field labels.
- `.gitignore` excludes `package-lock.json`. Yarn is the package manager, and `yarn.lock` is committed.

## Wording and order

- **British spelling** in everything people read (app, public site): colour, lustre, jewellery, play of colour. Enum names and field names stay as they are (`color`, `luster`, `JEWELRY`), so only labels change. Chemistry keeps the IUPAC "sulfur" / "sulfide".
- **Section order** everywhere (form, details, public page, Publish dialog): Scientific identity / What it is, Size & weight, Appearance, Physical properties, Origin & acquisition, Notes.

## Conventions

- **Commit messages use the format `Day N: <summary>`.** N counts the separate days the owner has worked on the project, and they want to see the final count at the end. Look at `git log` for the latest N. Reuse it for more commits on the same day, and add one on a new day.
- The project started with GitHub Copilot (Days 1–6) and switched to Claude Code on Day 7. The Copilot instruction files were removed then; this file replaces them.
- Backend:
  - Use the standard Maven layout, feature packages, and Java 25 features (records, `Math.clamp`, and so on).
  - Use **constructor injection**, not `@Autowired` fields.
  - Put configuration in `application.properties`, overridden by env vars in Docker and on the VM.
  - Add JUnit 5 + Mockito tests for services, and `@WebMvcTest` tests for controllers.
- Frontend:
  - Use TypeScript strict mode and MUI components, styled through `sx`.
  - Keep API calls in `specimens/api.ts`.
  - Give interactive elements accessible names, and add Playwright tests for new UI flows.
- Comment code at about the density the existing files have: a header comment per file and JSDoc on public methods.
