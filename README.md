# QCMify — app + tooling (v1.22.3)

The revision app plus the development tooling around it. The app itself is still a
single `index.html` with no runtime dependencies; everything else is only needed
for content QA, manifest generation and browser tests.

```
qcmify/
├── index.html                 the app (open this)
├── editor.html                question-bank editor (open this to edit JSON)
├── sw.js                      service worker — offline shell + banks
├── manifest.webmanifest       installable PWA metadata
├── icon.svg                   vector app icon
├── icon-192.png               PWA icon (192×192)
├── icon-512.png               PWA icon (512×512)
├── icon-maskable-512.png      maskable icon (safe-zone padding)
├── apple-touch-icon.png       iOS home-screen icon (180×180)
├── og-image.png               social preview (1200×630)
├── telegram-poster.svg        Telegram promo poster (880×660)
├── i7ssen-icon.png            i7ssen Academy header icon (48×48)
├── package.json               dev scripts only
├── tests/
│   ├── run.mjs                unit suite (60 checks)
│   ├── fixtures/              small sample bank for the unit suite
│   └── e2e/                   Playwright — static server, config, 7 specs
├── tools/
│   ├── build-manifest.mjs     generates manifest.json for the data repo
│   └── validate-data.mjs      content QA (conflicting keys, bad answers, tags…)
└── .github/workflows/
    └── validate.yml           CI template — copy `.github/` to the repo root
```

## Try it

Open `index.html` in a browser. Three behaviours to know:

- **No `manifest.json` yet?** The app falls back to the old eager prefetch, so
  everything still works — just without the fast counts.
- **Service worker** requires a secure context: `https://` or
  `http://localhost` / `http://127.0.0.1`. Opening the file directly (`file://`)
  skips it, because browsers cannot register a worker there. A `file://` copy
  reads the banks from the published data root; served copies use the sibling
  `questions/` folder, so previews and mirrors work without editing the code.
- **Old question links** (`index.html#module=neurologie&q=<hash>`) still resolve
  if you already have one, but the app no longer generates new per-question links.

## Bank editor

Open `editor.html` from the same folder as the app. It loads a bank JSON, shows
one editable card per question (stem, options, correct answers) and saves each
question separately once its fields validate. Chrome/Edge can write straight to
the opened file; other browsers download a corrected copy to replace in the repo.

The per-question **“Tu dois revérifier celui-ci”** checkbox stores an optional
`needsReview: true` on that question. In quiz mode the flag stays invisible until
the answer is verified, then drops in from the top of the page as a review
banner and leaves a light-red card frame.

## What changed in 1.22.3

- **i7ssen Academy icon hidden (temporary).** The top-bar icon, its “Découvrez
  notre nouvelle plateforme” callout and the thin rule that separated it are no
  longer drawn, and its language/localStorage wiring is skipped — so the space
  and the extra work both go. Nothing was deleted: set
  `window.I7_ACADEMY_ENABLED = true` in the small switch block above `<header>`
  to bring it back. No data change.

## What changed in 1.22.2

- **Telegram poster on open.** The poster stays lazy at page load but is requested
  eagerly the moment the promo dialog opens, so the panel never shows a blank
  image. No data change.

## What changed in 1.22.1

- **Render queue hardening.** A cancelled render can leave a queued animation
  frame or timer callback behind; it now checks that it still owns the queue
  before clearing the newer render's handles. No visual or data change.

## What changed in 1.22.0

- **Faster long result lists.** Card batches grew from 12 to 24 per frame and
  are now scheduled on animation frames, with a timer watchdog for tabs where
  rAF is paused. A full 799-card gastro list renders in roughly half the time,
  and the queue resumes immediately when a background tab becomes active.
- **Less DOM per card.** Empty Type K attributes, the empty result wrapper and
  the repeated box-selection work on non-Type-K cards are gone: 799 cards now
  create ~760 fewer nodes and every option click does less work.
- **Cheaper progress updates.** The module progress bar is built once and then
  only its width, label and ARIA values change, so it keeps its animation
  instead of being recreated after each verification. The mistakes counter is
  only repainted when its value actually changes.
- **Non-blocking font load.** Inter now loads after first paint (system fonts
  render immediately), and the Telegram poster loads lazily instead of on every
  page view.
- **No data changes.** Question banks, their keys, flags and `DATA_VERSION` 18
  are untouched.

## What changed in 1.21.0

- **Duplicate alignment.** The twelve 2025 R2/R3 pairs with shuffled choices now
  use the R2 option order, with their answer letters remapped to match.
- **Conflicting duplicate keys.** Six genuine disagreements were corrected:
  hydatid cyst, RGO, METAVIR, TB peritonitis, oesophageal cancer and acute
  pancreatitis. The hiatal-hernia 2023/2024 pair was intentionally left
  untouched.
- **Review flags.** Thirty unresolved gastro items now carry `needsReview: true`
  (32 flags in the bank when the two existing ones are included).
- **Top review banner.** The in-card review tag is gone. A themed banner drops
  from the top of the page after verification, stays for nine seconds, pauses the
  reading flow without blocking the question, and can be dismissed by click or
  Escape. It is hidden in print and respects reduced-motion settings.
- **Data refresh.** `DATA_VERSION` moved to 18 so returning clients fetch the
  corrected bank.

## What changed in 1.20.0

- **Type K presentation.** Numbered propositions are extracted from the stem
  and shown as grey boxes between the stem and the A–D combinations. The boxes
  sit two-up on desktop and one-up on narrow screens.
- **Blue combination preview.** Selecting a combination option highlights the
  propositions it references (for example A = 1+3+5 colours boxes 1, 3 and 5)
  before the answer is checked.
- **Copy and print.** The copy button now prints the statements as a numbered
  list instead of a run-on stem, and print styles keep the boxes readable.
- **No data changes.** The gastro bank, its keys and `DATA_VERSION` are
  unchanged.

## What changed in 1.19.0

- **Year-4 gastroenterology bank.** 799 questions from 17 usable papers
  (2020 R1 and 2021–2026) mapped to the 33 gastro courses and the 8 TD review
  themes — 41 lessons in total.
- **Coverage.** The bank spans the full supplied programme, from functional
  bowel disease and biliary lithiasis through cirrhosis, portal hypertension,
  inflammatory bowel disease, tumours, trauma and the acute-abdomen TDs.
- **Exclusions.** The 2020 R2 paper carried no answer key (50 questions left
  out); 12 annulled questions, two 2024 R3 questions with blank statements and
  one 2024 R1 question with a truncated option were also excluded.
- **Review flags.** Two reconstructed keys (2022 R2 Crohn anti-TNF and
  appendicitis clinical signs) carry `needsReview: true`.
- **Data refresh.** `DATA_VERSION` moved to 17 so returning clients fetch the
  new bank and manifest.

## What changed in 1.18.1

- **Telegram promo on deep links.** The poster now waits for the initial route
  to finish and appears on year and module links too, not only on the home page.
  It still never opens during a running exam.
- **Uro–Nephro review flags.** Nineteen questions now carry
  `needsReview: true` for a second look; no answer key was changed.
- **Wording cleanup.** Terminal haematuria is now “Fin de miction”, the missing
  2022 R3 alpha-receptor option has a real distractor, and the 2022 R1
  CCB question no longer asks for “réponses fausses” after a negative stem.
- **Data refresh.** `DATA_VERSION` moved to 16 so returning clients fetch the
  flagged bank and wording fixes.

## What changed in 1.18.0

- **Review flags.** A bank question can carry `needsReview: true`. After the
  learner verifies it, a light-red **“Tu dois revérifier celui-ci”** tag appears
  under the correct/partial/wrong result and the outer card frame turns the same
  light red. Supported phones also get a short vibration.
- **Copy without spoilers.** The copy button now copies the stem and choices
  only; the answer key is no longer included.
- **Question-bank editor.** New `editor.html` for opening a JSON bank, correcting
  a question’s stem/options/key and saving it independently, with search, a
  review filter and per-question validation. The editor preserves the bank’s
  one-question-per-line format and its CRLF/LF line endings.

## What changed in 1.17.5

- **Endocrinology answer audit.** Corrected 15 answer keys across the 2020–2026
  endocrinology bank (adrenal causes, Cushing, thyroid nodules/cancer,
  hypocalcaemia, pituitary adenomas, diabetes treatment and surgical
  indications). The 306/386 cataract pair is intentionally left as two
  different variants.
- **Wording fixes.** De Quervain now uses fibrinémie (not ferritinémie), the
  propranolol option now says T4 → T3, and the cardiothyreosis option now says
  decompensated heart failure instead of “insuffisance thyréotrope”.
- **Data refresh.** `DATA_VERSION` moved to 15 so returning clients fetch the
  corrected bank.

## What changed in 1.17.4

- **Teacher review adjustment.** The 2025 R2 kidney-size variant now offers
  Alport, Berger, and Alport + chronic pyelonephritis; the false statement is
  the combined Alport + pyelonephritis option (key `C`).
- **Data refresh.** `DATA_VERSION` moved to 14.

## What changed in 1.17.3

- **Teacher review adjustment.** Restored the original `BE` key on the CKD /
  preserved-kidney-size question (IgA nephropathy + lithiasis). All other
  corrections from 1.17.2 are unchanged.
- **Data refresh.** `DATA_VERSION` moved to 13 so returning clients fetch the
  revised key.

## What changed in 1.17.2

- **Uro-nephrology answer audit.** All 616 questions were revalidated
  structurally, and every lesson section was reviewed for topical fit. Thirteen
  answer keys were corrected across sixteen questions, including dialysis scope,
  renal-biopsy indication, preserved kidney size, haematuria origin, hyperalgic
  colic, retrograde ejaculation, IIEF-5, torsion pain, palpable prostate findings
  and gross-haematuria drainage.
- **Duplicate conflicts unified.** The two dialysis questions now both select
  peritoneal dialysis + haemodialysis; the two renal-biopsy questions both select
  “systematic in adults”; the two kidney-size questions both select ADPKD as the
  false option; the two haematuria questions both select lithiasis + LGM.
- **Clearer options.** The paraneoplastic phosphate option now reads
  “hypophosphataemia”, the stone case uses non-contrast CT as the single
  reference examination, and the obstructive-anuria case now offers urgent
  percutaneous nephrostomy instead of open surgery.
- **Data refresh.** `DATA_VERSION` moved to 12 so returning clients fetch the
  corrected bank.

## What changed in 1.17.1

- **Repeat return lands on the clicked question.** Exiting an inline repeat
  session restores the exact card you opened it from, at the same viewport
  offset, instead of jumping to the first occurrence or to the top.
- **Opaque repeat action.** The yellow/red `Revenir à la question` button now
  has a solid white fill; its tinted text, border and outer glow stay coloured,
  so question text can no longer show through the button.
- **First-tap filters on iPhone.** Filter rows toggle on the first tap, with a
  completed-touch fallback for iOS and hover styling disabled on touch devices.
  Slight finger movement while scrolling no longer selects an option.
- **Uniform TD labels.** Every module now uses `TD. Name`; numbered prefixes
  such as `TD 1.` and `TD 01.` and dash prefixes such as `TD -` are gone.
- **Data refresh.** `DATA_VERSION` moved to 11 so returning clients fetch the
  renamed lesson labels.

## What changed in 1.17.0

- **Inline repeat sessions.** Tapping **Répétée** now opens every occurrence
  directly below the clicked question instead of a compact ↑/↓ row. Same-key
  groups use the yellow treatment; groups whose occurrences disagree use red.
  A matching yellow/red **Revenir à la question** button replaces the normal
  filters button for the whole session, and both entry and exit are animated.
- **Classification audit.** Course-specific questions that were sitting in TD
  filters moved to their core course (including glomerular disease, torsion and
  testicular tumours); TD06 is now inactive, leaving 24 active lessons.
- **Mobile filters.** First-tap selection is fixed for course/rotation/year rows,
  with touch-action tuning so a single tap no longer needs a double tap.
- **Data refresh.** 616 questions across 24 active lessons; `DATA_VERSION` moved
  to 10 so returning clients fetch the corrected bank.

## What changed in 1.16.1

- **Uro-nephrology rebuilt for year 5.** Replaced the old 435-question bank
  with 616 questions from all 15 provided papers (2021–2026), organized into
  the 16 core courses and the 9 TD review themes.
- **Data refresh.** Manifest counts now report 616 questions and 25 active
  lessons; `DATA_VERSION` moved to 9 so returning clients fetch the new bank.

## What changed in 1.16.0

- **Endocrinology for year 5.** Added 498 exam questions from 2020–2026,
  organized into the 18 core courses and the TD review themes.
- **Data refresh.** The module now appears in year 5 with its own question and
  lesson counts; `DATA_VERSION` moved to 8 so returning clients fetch the new
  bank.

## What changed in 1.15.1

- **i7ssen goes live.** The header icon and its callout now open
  `https://abdraoufbenabbes.github.io/i7ssen-academy/`.
- **Callout retires after use.** Clicking the icon or the bubble fades it out and
  stores `qcm-i7-seen`, so it stays gone for returning visitors.
- **Tighter Telegram hover.** The halo is a centred 30 px circle with no 1 px
  lift, so it lines up with the icon and the rest of the row.

## What changed in 1.15.0

- **Leaner top bar.** The “QCMify” wordmark and the in-app sound switch are gone;
  the mark alone returns home, and the device volume is the only mute control.
  An i7ssen Academy icon now sits beside it, then a thin rule, then the Telegram
  channel icon, with a frosted callout below it reading “Découvrez notre nouvelle
  plateforme” (“Discover our new platform” in English).

## What changed in 1.14.0

- **Faster, smarter Telegram nudge.** The prompt now opens about 0.9 s after the
  first paint instead of after 2.4 s. Closing it with X, the backdrop or Escape
  brings it back after 24 hours. Visiting the channel via the poster or
  “Abonnez-vous maintenant” schedules a 30-day reminder; the new “Déjà abonné”
  link below the button stops it permanently. The last action is stored under
  `qcm-tg-promo` (`{ v, stop, mode, at, nextAt }`); old `{ at, clicked: true }`
  entries remain permanently suppressed.
- **Top-bar channel link.** A Telegram icon sits just after the QCMify logo and
  opens `https://t.me/QCMify` in a new tab.
- **Self-contained poster.** `telegram-poster.svg` (880×660) uses the app palette
  and is precached by the service worker. Both the poster and the
  “Abonnez-vous maintenant” button open the channel in a new tab.

## What changed in 1.12.0

- **Copy a question.** Each card has a small copy button. It writes a plain-text
  block to the clipboard in this exact shape:
  `Question` / `Les Choix`, with the options lettered A–E. Since 1.18.0 the key is
  deliberately omitted so a copied question does not spoil the answer. A toast
  confirms “La question a été copiée”. The copy is independent of the user's
  current selection; HTML tags are stripped and entities decoded.
- **Repeat arrows follow the display order.** Up goes to the occurrence above,
  down to the one below, with no wrapping; the arrow is disabled at either end.
  Long jumps use an instant scroll and re-center once the card has laid out.
- **Interaction polish.** The tap sound is back on every click, including empty
  space, and waits for the AudioContext to resume before playing. Option text is
  selectable, the confirmation toast now appears at the top of the screen, and
  “intelligemment” has a theme-coloured glow.

## What changed in 1.11.0

- **All matches, no pager.** After any filter change the total count appears
  immediately and every matching card is appended in small time-budgeted batches
  (about 12 per 16 ms, with only the first 24 animated). The “Afficher plus”
  button is gone; deep links and repeat arrows still scroll to their target once
  the target card has been appended.
- **Performance pass.** Sanitised stem/option markup is cached per question,
  question lookup uses a qid map, answer changes compute progress stats once,
  scroll work is coalesced to one animation frame, offscreen cards use
  `content-visibility:auto`, and the expensive fixed/backdrop-filter backgrounds
  were removed. The home-card cascade is 60 ms instead of 300 ms.
- **Generated manifest included.** `questions/manifest.json` now lists the six
  banks available then (3,576 questions) so opening a year does not prefetch every
  bank.
  Copy it into the data repo alongside the bank folders; regenerate it when the
  banks change.

## What changed in 1.10.0

- **Repeated-question detection rewritten.** A pair is repeated when either of
  these holds:
  1. the stems are **nearly identical** (fuzzy weighted Jaccard after stopword
     removal, light stemming and a small synonym map) **and at least 2 answer
     choices are identical** (order, accents, case and punctuation ignored);
  2. **all choices but one are identical** (4 options require 3 shared, 5 require
     4), even when the stem is inverted (“which is true” vs “which is false”).
     A minimal stem-overlap floor (`REPEAT_INVERTED_TEXT_FLOOR = 0.20`) is still
     required so unrelated questions sharing a generic option set are not linked.
  Arbitrary unseen synonyms still need an entry in `REPEAT_SYNONYMS` for
  condition 1; condition 2 only needs the small overlap floor.
- **Answers are no longer shared.** Each occurrence has its own key and progress.
  Answering one row does not mark the others as done.
- **Visual comparison.** A yellow **Répétée** tag marks a repeated question; it
  turns red when the occurrences disagree on the answer key. Clicking the tag
  reveals ↑/↓ arrows and an `n/total` counter. The arrows follow the currently
  displayed order, stop at the first/last visible occurrence, and a long jump is
  followed by a reliable re-center.
- **Removed the per-question copy-link and Telegram report buttons.** Screenshots
  are the intended way to flag a question, so the extra controls and their report
  plumbing are gone.
- **Old links remain readable.** The router still accepts `#module=…&q=…` for
  previously shared links, but no new link is created.

## What changed in 1.9.0

- **Progress survives data edits.** Answers are stored per occurrence and
  validated per key, so adding, removing or rewording one question no longer
  wipes a student's whole module history. A changed stem/options/answer changes
  only that occurrence's key.
- **No lost answer on navigation.** The 250 ms persistence debounce is flushed
  before a module switch, and an abandoned exam is restored under its own module
  slug (the previous code could persist it against the module being opened).
- **Portable data path.** `DATA_BASE` is now `./`, so the bank and manifest are
  same-origin in production, on localhost, and on any mirror. The service worker
  can therefore cache the banks everywhere.
- **Manifest retry.** A transient manifest failure is retried after 15 s instead
  of being cached as “no manifest” for the whole session.
- **Question-key collisions.** Occurrence keys include the content hash, exam
  year, rotation and an occurrence counter, so two different questions can never
  share answer state even if the hash collides.
- **Focus and keyboard.** `Esc` returns focus to the filter trigger it closed.
- **Sound.** The tap now plays only on interactive elements; clicking empty space
  is silent. The validate button still plays the answer motif, and the mute
  preference is remembered.
- **PWA/share.** Added PNG 192/512, maskable and iOS icons, plus `og:image` /
  `twitter:image` (1200×630). Telegram/WhatsApp links now have a preview image.
- **Service worker.** A 4 s navigation timeout serves the cached shell on a slow
  (not just dead) connection, and cache writes are attached to the event.
- **Landmarks/no-JS.** Only one exposed `<main>` at a time; the `<noscript>` block
  now carries readable content instead of a one-line warning.
- **Version alignment.** `index.html`, `package.json`, README and `sw.js` all
  report 1.12.0.

The Google Fonts request (Inter) is intentionally unchanged: one render-blocking
stylesheet on first visit, cached afterwards, with the original font stack as the
fallback.

## Earlier feature pass (still current)

**Data loading**
- `manifest.json` supplies question/lesson counts and “coming soon” states, so
  opening a year does not download the banks. A bank is fetched only when a module
  is opened. Falls back to prefetch without a manifest.
- Prefetch is paced (4 at a time, 2 under Data Saver) for the fallback path.
- `MODULE_DATA` is an LRU of 6 modules instead of growing forever.
- Every valid row is kept. A question asked in 2024 · rotation 2 and again in
  2025 · rotation 3 is two rows, because the year/rotation filters need both.
  Rows identical in year, rotation and content are reported as data noise, never
  silently removed. Each row has its own answer state; repeated questions are
  grouped and tagged separately (see 1.10.0 above).

**Rendering**
- Selection toggles update classes/ARIA on the four buttons instead of rebuilding
  the card's `innerHTML` (keeps focus, one less layout pass).
- `getFilteredQuestions()` filters before copying.
- Filter dropdowns are only rebuilt when the module or language changes.
- One sort control only (exam year); courses keep a stable order (TD/Sim/TP last).

**Search**
- A ✕ button inside the search field appears when there is text; clears,
  refocuses and re-renders. `Esc` inside the field does the same.
- Printing works through the browser (`Ctrl/⌘+P`); the print stylesheet ships.

**Study features**
- **Exam mode**: random draw from the current filters, 10/20/30/all questions,
  optional timer, live countdown, score summary, auto-submit, “new set” / “leave”
  / “review my mistakes”. An abandoned attempt restores the answers it displaced.
- **Repeated questions**: yellow/red **Répétée** tag, ↑/↓ occurrence navigation,
  independent answers per occurrence.
- **Copy question**: plain-text Question / Les Choix block, without the answer
  key, with a confirmation toast.
- **Welcome shortcuts**: “Tout afficher” starts at the first question; all matching
  cards stream in progressively. “Au hasard” draws a question and applies its year,
  rotation and course.
- **Keyboard**: `1`–`5` toggle an option, `Enter` validates, `j`/`k` move between
  questions, `Esc` closes panels / clears search / returns focus.

**Polish**
- Inter webfont and the original font stack; the logo mark is a text glyph.
- Dark theme, with green `--success`.
- Web Audio sound effects, no audio files; device volume is the only mute control,
  and tap timbre is selectable with `?tap=pop|tick|tock`.
- Offline shell is network-first; banks are stale-while-revalidate, versioned by
  `?v=DATA_VERSION`.
- `?debug` enables informational console logs.

## Checks

```bash
node tests/run.mjs                         # 60 checks, no dependencies
node tools/build-manifest.mjs <data-dir>   # writes manifest.json next to the banks
node tools/validate-data.mjs <data-dir>    # exit 1 on blocking content errors
```

The unit tests read `index.html` and extract the real functions, so they cannot
drift from the shipped code. They cover i18n parity, normalisation (dedupe/clamp/
signature), answer classification, every card state (untouched, selected, partial,
wrong+missed, correct, hostile markup), persistence round-trips and manifest
helpers.

### End-to-end (Playwright)

```bash
npm install
npx playwright install chromium
npm run test:e2e
```

Seven flows: home + manifest counts, welcome → “Tout afficher” progressive rendering,
search + ✕, answer/validate + persistence across a reload, randomize (year +
rotation + course), exam mode draw + score, and year-1 back navigation.

The app's backend is intercepted per test with `page.route`, so the suite never
touches the network; `tests/e2e/server.mjs` (no dependencies) serves the app root
on `127.0.0.1:4173`.

**Release gate:** these suites must be run before deploying. They were not
executed in this build environment (no Node/browser available), so treat selectors
as the first thing CI should verify. `manifest.json` freshness and content
validation are wired as separate CI steps.

## CI

`.github/workflows/validate.yml` runs on every push that touches the JSON banks or
`index.html`: the app tests, a check that `manifest.json` is not stale, and the
content validator. Place it at the **root** of `qcmify-data` (together with
`tools/` and `tests/`).

The content step starts as **advisory** (`continue-on-error: true`) because the
current banks still have conflicting answer keys; delete that line once it passes.
The manifest step *does* block — a stale manifest silently shows wrong counts.

## Repo layout and deploying

```
qcmify-data/
├── index.html               ← the app
├── sw.js                    ← must stay at the root (its scope is the whole site)
├── manifest.webmanifest
├── icon.svg
├── icon-192.png
├── icon-512.png
├── icon-maskable-512.png
├── apple-touch-icon.png
├── og-image.png
└── questions/
    ├── manifest.json        ← generated: counts + availability
    ├── year1/  biochimie-s1.json …
    ├── year4/  cardiologie.json  infectieuses.json  neurologie.json
    └── year5/  gynecologie.json  locomoteur.json  pediatrie.json
```

1. App files go to the **root** (including the PNG icons and `og-image.png`).
2. Every `<slug>.json` goes in `questions/year<N>/` where **N is the study year
   from `CURRICULUM` (1–6)** — not the exam year stored inside the JSON. The slug
   must match `CURRICULUM` exactly (`locomoteur`, not `locomotoeur`), otherwise
   the module silently stays “coming soon”.
3. `node tools/build-manifest.mjs questions` → writes `questions/manifest.json`
   (it walks the year folders; duplicate slugs make it fail).
4. Bump `CACHE` in `sw.js` and `APP_VERSION` in `index.html` on each release;
   bump `DATA_VERSION` only when the banks change.

Do it on a branch: the merge is a single commit, so Pages rebuilds once and there
is no window where the app points at a folder that does not exist yet.

## Deliberately not done yet

- **Cross-module search** — needs a generated stem index and a ranking UI.
- **`curriculum.json`** — moving the 53-module tree out of the code is a repo
  refactor, and it would make the shell depend on a network file unless precached.
- **Content translation** (questions are French-only) and **content coverage**
  (6 of 53 modules have data) — editorial, not code.
- **SSR / per-question pages** — the app is a single hash-routed document, so
  individual questions are not separately indexable by crawlers. The static meta
  tags and the `<noscript>` content cover the home page only. Per-question links
  are no longer generated.
