# Math Arena v3 (v4.0.1)

A calm, step-by-step practice game for AMC 8 (Jan 24, 2027) and Math Kangaroo Level 3-4 (Mar 18, 2027), built as one
web page (React + esbuild). The player types a nickname on the device; nothing else about him is stored or sent.

## What's in the site folder (dist)

| File | What it is |
|---|---|
| `index.html` | The app (v3). A static poster shows while it loads. |
| `bank-<id>-1.js` … `-4.js` | The problem bank (2,057 problems + 36 guardians and 5 Comeback mini bosses, each with 4 number sets) in parts of about 1.4 MB, loaded in order by plain `<script>` tags; the names change with every bank. |
| `manifest.webmanifest`, `sw.js`, `icons/` | Installable app (Add to Home Screen) and offline play after the first visit. |
| `kit/` | The Hyrule art + music pack (fan art), packed into a few files: `kit.js` (music, sound effects, ocarina), `pack.js` (characters, bosses, items), `places/<scene>.js` (backgrounds, loaded per scene), `fonts.css` (fonts inlined), `CREDITS.md`. |
| `classic/index.html` | The previous live version, rebuilt from its source, for rollback. It still reads the old `mathArena.*` save keys. |
| `source.zip`, `source-kit-1.zip`, `source-kit-2.zip` (+ `source-bank.zip`) | The full v3 source: code, build tools, tests, bank and docs in `source.zip` (v3.7: when that would pass 3.5 MB, the bank's sources `bank/` are in `source-bank.zip`), the kit's pictures (`kit-src/img/`) in the `source-kit-*.zip` files. Unzip all of them into one folder. |

**Publishing:** copy everything in `dist/` to the repo root, replacing the old root files. Do **not** delete `calm/`.
Every file is under 3.5 MB (`tools/package.mjs` checks this) and there are fewer than 60 files. The packaging step also
scrubs every file (and every file inside the zips) for internal hosts, tool names and paths, and fails on any hit.
The service worker only handles its own files (and `kit/`), never `classic/` or `calm/`.

## The grown-ups corner fix (v4.0.1)

**Root cause** of "clicking Grown-ups shows *Oops, the quest tripped*" (right after the PIN): the corner's first section,
Reports, fed the weekly **Speed race** reports (kind `race`: no `tally`, `problems`, `firstTry` or `top`) into the quest
charts, and `MistakeChart` read `report.tally[...]` → `TypeError: Cannot read properties of undefined (reading 'concept')`.
It needs at least 2 quest-or-race reports among the last 10 with a race among them, in his save or in the Grown-up's own
@gp save (the race pops on the first quest of the week). The same code was in v3.9; a Grown-up run with a race made it show.

- Races are not quests: the quest charts and the skill table take only reports that carry a tally; a race row in the
  Sessions list reads "Speed race · N of 5 right" and opens the contest card.
- Every corner reader is defensive: reports (null entries, a non-list, missing tally / items / top / trail / boss, dates
  Safari can't parse), the shared **School Sync** code (read through a normalizer: books without tasks, items without
  codexIds, weeks that are not a list no longer crash Home or the corner; the stored code is never rewritten by reading),
  the Grown-up's stats line.
- Each corner section has its own error boundary: a broken section shows "This part couldn't load · Copy details" and the
  rest keeps working; the whole corner has one too (with Close).
- The error screen always offers one big **Back to Home**. The last error is kept on this laptop only
  (`mathArena.v3.lastError.v1`: message, stack top with file names only, where, app version, browser, time; no names, no
  PINs, no storage values); the corner shows "Last problem: … · Copy details" so a report is one tap.
- Tests: test/v401-crash-e2e.mjs (the exact failing states fail on the live v4.0 dist and pass here: races (two; one + a
  quest; in the Grown-up's save; a race made the real way in the live v3.9 app), older report shapes, School Sync shapes,
  the Hub 1.4 code and a v3.x-parser code through every screen; the click matrix at 1440 + 390; the error screen, the
  details, a broken section), test/v401-migration-e2e.mjs (storage from the live v4.0 dist after a session: nothing lost).

## One focused path (v4.0)

One 20-minute daily path instead of many doors. Nothing he earned or learned is lost: the same keys, read as they are
(test/v4-migration-e2e.mjs opens a live-v3.9 storage snapshot); every older kid screen stays in the source behind a
`FEATURE_*` flag (`src/v4/flags.js`), unreachable from his screens.

- **Home** = exactly three big buttons: **Today** ("20 min" / "Step k of 3" / "Done ✓"), **Review** ("n to review" /
  "All caught up"), **Play** (Speed Sprint). The family top bar stays: Back · title · ⏱ Today chip · the wallet 1.5
  counter ("🎁 🪙 N": his tokens; a tap opens **My rewards**: tokens, today's plan, the grown-up's reward list, his
  tickets) · ⚙ Grown-ups.
- **Today** (`src/v4/today.js`, state in `mathArena.v3.today.v1`, per player, local day): a story beat (Navi, one line,
  Start) → a warm-up of up to 3 items (missed items, then due memory-check pages) → the step: today's Codex page through
  the usual page flow (3-item quick check; the lesson only after a miss; the 4-of-5 exit check with a transfer and a "why"
  item; a fail re-teaches another way, then the check again) → **Done for today** (tokens today + wallet 1.5's "Next up").
  Today's page: the grown-up's **this week's school topic** (grown-ups corner › School sync) > the School sync code's
  class pages > the **Contest Path** week (AMC 8 weeks 1–8 to Jan 24, then Kangaroo weeks 1–8 to Mar 18) > his weakest
  strand (word problems, fractions, geometry first). Saturdays are mock days: the mini mock (12 questions, 30 min); the
  full AMC 8 mock (25 in 40) on Sat Jan 16, one week before the contest, and the full Kangaroo mock (24 in 75) on Sat
  Mar 13, each with its mistake review, then a 5-item check on the mock's weakest skill (both full mocks remind him there
  is no penalty for wrong answers, so he answers every question). Sat Jan 23, the day before the AMC 8, is a light
  confidence day: about 5 easy warm-ups, a one-screen strategy recap, and an early finish.
- **Review**: memory checks due (+1/+3/+7 days, local) first, then his missed items (same kind, new numbers).
- **Play**: one game, Speed Sprint (5 problems against the clock from the pages he is learning), with a **Play / Watch**
  toggle; Watch = a demo bot that solves 3 problems (earns nothing, no time). Play time counts only after Today is done.
- **Tokens only**: family-wallet 1.5.0 (byte-identical, pinned in tools/modules.json) pays no shards or rupees; the app's
  own `TOKENS_ONLY` flag keeps its earning calls quiet too. His saved balances, tickets and approvals are never touched
  (wallet 1.5 converts the old treasures once). The grown-up player earns nothing, as before.
- **Dropped from his screens** (code kept, data kept): the Learn / Contest / My progress / More doors, the quest roads and
  Levels & tests, Training camp, Homework helper, the Codex pages list, Word Wall, Contest Trail + trick cards, Kangaroo
  Comeback, the race door, Diplomas, Ocarina, Secret Treasures, the Market, the AI coach chat (static hints stay), the
  calm/ and classic/ links (both folders still ship). Direct links (#contest, #comeback…) open Home.
- **Viewer**: the Codex pages draw their figures and tables with innerHTML; an HTML-only Trusted Types default policy lets
  them render in the artifact viewer (scripts stay blocked).
- **Tests**: test/v4-flow-e2e.mjs, test/v4-crawl-e2e.mjs (the controls table + every control clicked + dropped hash
  routes + no reward UI), test/v4-migration-e2e.mjs, test/shots-v40.mjs (before) + the crawl's after shots, the grown-up
  suites on the v4 screens. The older suites test the archived v3.9 screens through test/lib38/pw-legacy.mjs; their
  payment assertions are listed in test/lib38/tokens-only.mjs (checked inverted: nothing pays now); wallet12-e2e and
  treasure-e2e are retired (wallet 1.5 removed what they test).

## Grown-up player (v3.9)

A grown-up can play every quest in a separate run, completely apart from his. The family modules are byte-identical
copies of family-wallet.js 1.4.1 and family-sync.js 1.3.3 (sha256 pinned in `tools/modules.json`; `tools/build.mjs`
refuses other bytes; `test/family-sync-unit.mjs` checks them too).

- **Who's playing?** A small card at the top of the Parent corner (Grown-ups): the wallet's own player switch
  (`FW.mountPlayerSwitch`), "Grown-up progress is saved on this device only.", and, while the grown-up plays, its own
  stats (minutes and lessons today, mastered units) and **My stats** (`FW.openPlayerStats`). His laptop: the switch to the
  Grown-up asks the family PIN (no family PIN set: the app's own PIN, through `FW.configure({ checkPin })`); right after the
  corner was unlocked with that PIN (within 2 minutes) the switch uses it at once: one PIN, held in memory only and
  cleared after the switch attempt, when the corner closes and after 2 minutes; back to him is one tap; after 30 idle minutes his laptop returns to him. A grown-up device (sync role `grownup`) opens as the Grown-up,
  and his run is view only there ("Viewing <name>'s run · view only"; it reads his copy from the family mirror).
- **Top bar:** the same bar; the wallet's today chip and counter become the "Grown-up" badge (view only: "View only").
- **Storage:** one wrapper, `src/player.js`; every app storage read/write goes through it (`test/grownup-unit.mjs` greps
  for any other use). The Grown-up's own copy of `mathArena.v3.data.v1`, `.nickname`, `.comebackStart`, `.mockResults`,
  `.active.v1`, `.sharpEyes`, `.tokenPending.v1`, `.tokenLedger.v1` is `<key>@gp`, plus its own book-quest marks in
  `mathArena.v3.schoolSync.done@gp`. Everything else stays shared; inside the save, the PIN, the look and the AI switch/cap
  are read from and written to HIS save. His keys never change and are never migrated; the Grown-up starts fresh (no copy
  of the classic save). The mode is remembered at load: if the wallet flips the player under the page (the 30-minute
  rule), saves are dropped and the app re-initializes as the new player at the next calm moment.
- **Grown-up rules:** no shards, rupees, tokens, tickets or chests (the wallet ignores its earning calls); Secret
  Treasures and the Market show a short note instead of his wallet; nothing counts toward his time, tokens, mastery,
  graduation or the Hub summary (`FS.writeSummary` is never fed; the Grown-up's mastery goes to
  `FW.player.reportMastery`). Everything is open: graduated units, every trick card and mini mock, Contest Day, every road
  and level (Levels & tests: **Play** any level, **Test out** of any level). First visit: **Start at** Beginner (Meadow
  road 1), Middle (Five Realms 3) or Advanced (Five Realms 5).
- **Sync:** `FS.register` lists only his keys, as before; `@gp` keys never sync. An update of his keys while the
  Grown-up plays never freezes or reloads the page.
- **Switching:** the site reloads on `familyplayer:change`; the single-file preview (memory storage) re-initializes in
  place, with a preview-only PIN 2468 shown on the PIN pads.
- **Tests:** `test/grownup-e2e.mjs` (1440 and 390: PIN gate, placement, a Grown-up level test end to end with his keys
  byte-identical, several switches, a grown-up device in view mode, the idle guard), `test/grownup-sync-e2e.mjs` (mock
  backend, two kid laptops), `test/grownup-preview-e2e.mjs` (the preview in a sandboxed CSP frame),
  `test/grownup-unit.mjs`, `test/shots-v39.mjs` (before/after).

## Simple & clear (v3.8)

The same games, an easier UI. Every feature is kept: it moved, it was not deleted.

- **Home:** one big **Continue** (today's next step: a quest in progress, memory checks, this week's Codex page, the
  trick card, a mini boss, a book quest, the weekend mini mock, Contest Day on its weekday, the next level test, else a
  quest), three doors (📖 **Learn** · 🏆 **Contest** · 🎓 **My progress**) and a small 📋 **More**.
- **Learn:** continue the Codex; Codex pages (a list), Quest, Training camp, Homework helper (with a school-sync code).
- **Contest:** Contest Day or the trail's next step; Contest trail, Kangaroo Comeback, Practice round, Race.
- **My progress:** My diplomas; Levels & tests, Word Wall, Secret Treasures, Market; the realm path, relics and
  today's plan as plain info.
- **More** (a list): sound, look, name, quest road, the ocarina, the calm/ and classic/ versions, the Parent corner.
- **The family top bar** (the same in all 4 family apps, `src/ui38/bar.jsx`): ← Back · title · ⏱ Today chip
  (family-wallet 1.3 `mountTodayChip`) · wallet · ⚙ Grown-ups. Two rows on phones.
- **Rules** (checked by test/rules38-e2e.mjs, test/quest38-rules-e2e.mjs, test/rules38-contest.mjs): one main button and
  at most 5 tappable things per action screen (a problem's answers count as one; lists in `[data-list]` count as one),
  instruction lines of at most 12 words, icons + words, body text 20 px, buttons at least 48 px, Check pinned on problem
  screens. test/reach38-e2e.mjs proves every kid feature is at most 2 taps from Home.
- **Learning time → tokens** (family-wallet 1.3 + family-sync 1.2, byte-identical): one tracker per page; minutes count
  only on learning screens (problems, Codex pages, memory checks, practice, lessons, mocks, the camp).
- **Single-file preview:** `node tools/preview.mjs` → dist-preview/math-arena-preview.html (one file, ≤ 1.6M characters,
  plain inline scripts, a static poster first, a trimmed bank).
- Old #routes (#contest, #comeback…, #cbtest), /calm/ and /classic/ keep working; saves and migrations are unchanged.

## Graduation (v3.7)

"New learning = treasure. Repeats = practice only." Every level-like unit graduates once and then stays closed:

- **Units** (one engine, `src/grad.js`, on the v3.5 mastery model in `progress.codex[unitId]`): Codex pages and trick
  cards (page ids), the 11 quest levels (`q-<road>-<level>`: the Meadow and Forest starter roads and the Five Realms),
  the Contest-trail levels (`tl-L1`..`tl-L5`) and the Comeback trails (`cb-<trail>`).
- **Graduating** = passing the unit's test at 80% or better with no hints, one try each: the Codex exit check (4 of 5,
  incl. a transfer and a "why" item), a quest level test (8 of 10; 4 of 5 on the starter roads), a trail level's mini
  mock (10 of 12), a Comeback trail test (4 of 5). **Test out**: any not-yet-started unit offers the same test with
  fresh items. Retakes never reuse the items of earlier tries (`rec.used`).
- **Closed**: a graduated unit can't be started from any map; its items come back only in the +1/+3/+7-day memory
  checks. A missed memory check reopens it as a re-teach; passing again pays 1 shard, once ever. A grown-up can
  unlock a graduated unit for 24 hours of review (Parent corner → Diplomas); review pays nothing.
- **Tokens** (`src/tokens.js`, family-wallet 1.2): `earnOnce` for graduation (2), re-graduation (1), each memory check
  passed when due (1), mastered (1), a boss beaten the first time (3), a trail level cleared (3), a grown-up confirm (1),
  a book quest (2), a mini mock's new best (1) / first time at target (2); `rupeesOnce` for correct answers (first
  correct per item in 30 days); time in memory checks and review counts but earns no shards (`isRepeat`). Failed tests
  pay nothing. The per-quest, per-lesson, per-practice, per-round and homework bonuses are gone. Wrong answers still
  call `answer(false)` for the wallet's rapid-guess check. Classic (/classic/) never pays family tokens.
- **Home**: the Graduation path ("Next up: …") and "My diplomas"; the Parent corner's Diplomas tab; the family summary
  adds graduated counts per kind and this week's graduations.
- **Modules**: family-sync.js 1.1.0 and family-wallet.js 1.2.0, byte-identical (sha256 pinned in
  test/family-sync-unit.mjs); Math registers its own merge score (`src/family/score.js`).

## Family Sync (v3.6)

One central setup place for the family apps (the Family Hub page) and sync between the grown-up's laptop and his laptop,
through the shared `src/family-sync.js` (byte-identical in every app, like `family-wallet.js`). Not connected = exactly the
old behavior (no `familyApps.*` keys are written).
- Keys: the School sync code is a family SETTING written by the grown-up (his book "done" marks stay local); the save,
  nickname, Comeback start and mock results are PROGRESS; quest-in-progress, mute, keypad, migration, backups, AI usage and
  every classic `mathArena.*` key stay on this laptop only (the classic save and the migration are untouched).
- The grown-up PIN checks go to the family PIN when connected (`src/pin.js`); the Hub's look maps to the app's look.
- A weekly summary for the parent's dashboard (`familyApps.summary.math.v1`): minutes, problems and accuracy, careful
  reading, Codex learned / mastered / confirmed, the Comeback meter, mini-mock and Contest trail bests, last active.
- Parent corner: a "☁ synced" dot ("sync paused" if the save were ever over the sync limit), a Family sync tab with the
  Connect panel, and a practice-copy banner on a grown-up device. Updates from the Hub wait for a calm screen.
- Save size: kept well under the 300 KB sync limit (trimming oldest detail first past 150 KB; a 6-month heavy-use test
  stays under 200 KB). Tests: `test/family-sync-unit.mjs`, `test/family-sync-e2e.mjs` (two browsers with the mock server
  in `tools/mock-server.mjs`).

## The full Codex + Contest trail (v3.6)

- **All 62 Codex pages** of the concept map are in (29 new: equations from stories, guess my rule, fraction of a number,
  GCF × LCM, divisibility, long division, Venn diagrams, count both ends, arrangements and factorials, logic grids, angles,
  parallel and perpendicular, symmetry, area on a grid, perimeter and area, flips/turns/slides, cubes and nets, units
  digits, perfect squares, cycles with remainders, growing patterns, binary, smart computations, equivalent / mixed /
  compared fractions, negatives on the number line, unit conversion, number puzzles). Every page has the same parts and the
  full mastery model (quick check, exit check with a transfer and a "why" item, memory checks, a mini boss), and the Home
  line and Today's quest pull them week by week.
- **New hands-on models** for the Watch cards: a real protractor (inner and outer scales: "which 0 did you start
  from?"), a line sorter, a mirror-fold and turn tool for symmetry, flip/turn/slide moves, a draggable Venn diagram (2 and
  3 sets), a function machine, cube nets that fold (and building views), an area and perimeter grid (count, split, box,
  join), binary flip cards and a units-digit / pattern cycle strip.
- **Contest trail** (Codex › Contest trail): 21 trick cards, each a mini page with its own mastery check and ~10 new
  contest problems, and 5 levels (Kangaroo 3-pointers, Kangaroo 4/5-pointers, AMC 8 questions 1–8, 9–16, 17–25). Each level
  has its own 12-question mini mock; later runs draw fresh mixed mocks. Gate: the level's cards Mastered + 2 mini mocks
  at the target. One main action on the map: "Continue: <next card or level>". Today's quest uses one trick card a day.
- Problems: 703 new original problems (434 on the pages, 209 on the trick cards, 60 in the level mocks) and 116 mini-boss
  variants (348 hits), each solved again by independent checkers: 0 answer-key errors. Earlier problems are unchanged.
- **Faster first screen:** the Codex page content and the hands-on models now load after Home is on screen, like the Codex
  problems (index.html is smaller than in v3.5). A Codex screen opened in the first moments shows "Opening the Codex…".
- One function for every grown-up PIN check (`src/pin.js`) and one place that writes the save (`Store.persist`).
- Market: a Lens of Truth look for the careful-reading button (cosmetic). Older bank items now get a specific Lens moment
  too (the misread type is read from the wrong choice's note).
- Tests: `test/trail-unit.mjs`, `test/trail-e2e.mjs`, `test/codex-pages-e2e.mjs` (every new page, both sizes),
  `test/shots-v36.mjs` (the three looks), `test/cx-wa.mjs` … `test/cx-we.mjs` (the new models: mouse, touch, tap).

## Codex of the Sages + Lens of Truth (v3.5)

One clear, consistent way to learn each key idea, linked to the words used in different classes, with mastery that is
CONFIRMED, and careful reading as a core skill.

- **Codex of the Sages** (Training camp › Codex, the Home weekly line, Today's quest): strands per Sage (Rauru: number
  sense; Saria: patterns; Darunia: × ÷; Ruto: fractions; Impa: logic and counting; Nabooru: geometry; Zelda: word problems
  and algebra; Sheik: the Lens of Truth, careful reading; neutral names in the other looks). 33 pages now (the concept map's
  other ids are listed as "coming soon"). Every page teaches ONE main method in the same order: big idea (one sentence and
  a picture) -> watch (an interactive model) -> try with me -> you try (Help ladder, a twin after a miss) -> same idea,
  other names -> watch out -> exit check -> mini boss.
- **Mastery model** (`src/codex/mastery.js`): a 3-item pre-check ("You already know this!" fast path); an exit check of 5
  fresh items with no hints, incl. a transfer and an "explain why" item (4 of 5 = Learned); a failed exit re-teaches with a
  DIFFERENT representation (e.g. bar model -> number line); memory checks at +1, +3, +7 days (2 fresh items each, mixed
  with other ideas) -> Mastered; a miss sends it back to Learning; a grown-up can confirm on paper with the PIN ->
  Confirmed. Status and dates per idea in the save (`progress.codex`). The Kangaroo Comeback trails get memory checks too.
- **Hero's 4 Steps** everywhere (quests, practice, the Codex): Read (underline every number and condition, circle the
  question) -> Draw (a line diagram = bar model) -> Solve (one line per step) -> Check. Codex clues use the same names.
- **Lens of Truth** (`src/reading/`): a one-tap Read check before multi-sentence word problems (tap the question sentence,
  pick what is asked from 3 paraphrases, or tap every number), adaptive (10 clean reads in a row -> 1 problem in 3; a misread
  -> every problem again); "Read slowly" (one sentence at a time, read-aloud with word highlighting); the Lens button shows
  trap words only after the first read; wrong choices tagged with the misread they come from give a "Lens moment" and are
  logged; other misses ask "What happened?"; Sharp Eyes: 10 clean reads = +1 shard (2 a day); AMC sprint practice shows
  each question alone for 10 seconds first.
- **School sync** (Parent corner › School sync): a private code "MA1:" + base64(UTF-8 JSON) links his classes to the Codex
  (this week's topics, other names, book quests, method notes). Stored only in this browser
  (`mathArena.v3.schoolSync.v1`), never synced, never in backups, never in the app's code.
- **Parent corner › Mastery**: status, dates and first-try accuracy per idea, the week's summary, ideas to re-learn, and a
  Reading row (read-check accuracy, misreads this week, top trap types).
- **Rewards** (Family Wallet): Learned = finishUnit, a mini boss or Mastered = beatBoss size, Confirmed = +1 shard,
  Codex time counts as active learning time.
- Problems: 545 new original problems and 128 mini-boss variants (929 answers in all), each solved again by independent
  checkers (0 answer-key errors). All earlier problems are unchanged.
- Fast first screen: the Codex problems live in their own bank file(s) and load after Home is on screen (a Codex screen
  opened sooner waits a moment for them); the Hyrule pictures (kit/pack.js) are also asked for after the first screen. The
  core bank files are byte-identical to v3.4's. Tests: `test/codex-unit.mjs`, `test/reading-unit.mjs`, `test/codex-e2e.mjs`,
  `test/reading-app-e2e.mjs`, `test/reading-e2e.mjs`, `test/cx-cxw2.mjs`.

## Family Wallet (v3.4)

Math Arena now shares one wallet with Language Quest, Code Quest and Music Quest (same browser, same origin), through
`src/family-wallet.js`: one framework-free file that every family app copies unchanged (its header documents the
storage keys, the rules and the API; its unit tests run with `node test/family-wallet.test.cjs`).

- **Shards**: Math Arena earns Wisdom (Language Quest Courage, Code Quest Power, Music Quest Song). A reward costs a full
  set: by default 3 shards from each app in the set (the parent can switch to "any app", 3 per app in the set, and pick
  which apps are in the set). Claiming spends the shards and adds a ticket; a grown-up approves it with the PIN.
- **Earning in Math Arena**: every 10 active minutes on a learning screen (quests, Training camp, the Comeback, Contest
  Day; never Home, the market or settings; only while the page is visible and he tapped in the last minute; at most 6 a
  day); +2 for a finished quest (3+ answers), Training camp lesson, Comeback lesson or practice, contest round or mini
  mock; +3 for a beaten temple guardian or Comeback mini boss; +1 for a problem solved after a miss or a clue (3 a day);
  +1 per Gold Skulltula (each secret, which replaces "3 tokens = a ticket"); +1 at every 3-day streak.
- **Shared rupees**: +1 per correct answer (at most 20 per quest or practice round), +10 per finished unit, +25 per boss,
  +50 on a "Triforce Day" (shards in every app of the set that day). 3+ wrong answers within 5 seconds pause earning for
  a minute. The in-quest rupee count and the rank keep Math Arena's own lifetime total, so spending never lowers a rank.
- **The Hyrule Market** (My progress › Shop): one shared catalog of cosmetic and creative items (Home backgrounds,
  buddies, Navi colors, Hero's Room trophies, Home music, titles, and per-app items such as Math Arena arena skins).
  Math Arena's tunics and shield are still sold there. A weekly new item, "Save for this" (a goal bar on Home), the
  Hero's Room showcase, and "You can afford X!". Nothing buys a learning shortcut; nothing is random.
- **Top bar**: a mini Triforce (plus the note) with the shard counts and rupees; it opens the Treasure Wallet (Triforce
  progress, rupees, the goal, Today, Claim a reward, My tickets, and the Secrets tab, House of Skulltula).
- **Parent corner › Rewards**: the wallet settings, the reward list with costs, a ledger of the last 50 events, a weekly
  report, Mark as used and a manual adjust with a reason.
- **Migration (once)**: waiting Skulltula tokens become Wisdom shards, unspent rupees join the shared balance, and items
  bought in the old shop carry over and stay worn. Nothing is written at load when there is nothing to move.
- Code: `src/family-wallet.js` (shared), `src/wallet.jsx` (Math Arena's glue). Tests: `test/treasure-e2e.mjs`.

## Secret Treasures (v3.3)

18 hidden tokens to collect: Gold Skulltula tokens in the Hyrule look, golden beetles in Starlit Grove, gold stars in
Classic. Every N tokens (parent setting, default 3) earn one Reward Ticket for a real-world reward from the parent's list.

- **6 secrets to find** (subtle, one-time, a faint shimmer about every 20 s): a glint on the hub, three knocks on the
  Comeback host, a lost treasure at the end of the temple path, a secret ocarina song (the existing secret songs count; the
  ocarina is now in every look), three knocks on the shop sign, the Contest Day door.
- **12 secrets to achieve**: finish each of the 5 Comeback trails, beat a temple guardian with no clues, play 3 and 7
  days in a row (the longest run ever counts, so it never goes down), beat your mini-mock best, explain 10 answers in
  words, a sprint with no blanks, 20 twin problems solved. Earlier play counts (credited when the Secrets page opens or
  after the next quest, round or lesson).
- **Top bars** show a small token counter; it opens the Secrets page ("House of Skulltula"): found count, a cryptic hint for
  each unfound secret, progress bars, the next-ticket bar and My tickets.
- **A ticket**: the chest opens, he chooses a reward, then a ticket card ("… · earned in Math Arena · Show a grown-up!")
  with "Grown-up: approve", which asks for the PIN and marks it used.
- **Weekly cap**: tickets per local Sun–Sat week across all three apps stay at or under the cap; over it, tokens wait
  ("Your treasure chest is full this week. Your Skulltulas will wait for next week!").
- **Parent corner › Rewards**: edit the list (emoji + text, up to 8), tokens per ticket (1–10), weekly cap (0–14), on/off,
  every app's tickets with "Mark as used". Shared by Math Arena, Language Quest and Code Quest on this browser.
- **Shared storage** (same origin, same design in all three apps): `familyApps.rewards.v1`
  `{version:1, enabled, tokensPerTicket, weeklyCap, rewards:[{id,emoji,text}], updatedAt}` (defaults written only when
  missing, re-read before every use) and `familyApps.tickets.v1` `[{id, app:"math", rewardId, rewardText, emoji, earnedAt,
  status:"earned"|"used", usedAt}]` (read-modify-write, other apps' entries kept, newest 200). Found secrets and waiting
  tokens are in Math Arena's own save (`progress.treasures`). Code: `src/treasure.js`, `src/treasure-ui.jsx`.
- Tests: `test/treasure-unit.mjs`, `test/treasure-e2e.mjs`.

Hero names from the classic save are read whether they were stored JSON-encoded or plain; a 1–2 letter name shows, and
'""' (a skipped name) keeps "add your name" (`test/nickname-e2e.mjs`, with the v2 Realm 2 → Fire Temple save).

## Kangaroo Comeback (v3.2)

A calm, game-like section that strengthens a few contest skills, hosted by Kaepora Gaebora (in the other looks, that
look's mentor). It is generic: no scores, test details or names are in the code or content.

- **Five trails**, each with 3–4 short hands-on lessons (3 minutes or less), then 5 practice problems, then a mini boss
  (a 3-hit story problem with 4 number sets; wounds carry over like any guardian):
  - **Story Detective** (word problems): circle the question; tap-to-build rows × columns; act it out with swap tiles and a
    back-and-forth cycle strip (find the 53rd by grouping); a Roman-numeral decoder ring; work backwards with coins.
  - **Fold & Spin Lab** (spatial): fold/punch/unfold simulator (predict, then watch); gear stepper; T-block tiling by drag;
    cut-the-corner; alternating necklace checker.
  - **Impa's Logic Puzzles**: drag kids into seats with rules; people onto floors with clues; "the most anyone ate" bars.
  - **Patterns & Paths**: matchstick growing patterns (find 1 + 5n, not 6n); trace every path, then 2 × 3 = 6; magic triangle.
  - **Contest Habits**: "Trust your first answer unless you can name the mistake" (answers flip right → wrong when changed
    for no reason); "Never leave a blank: rule out, then guess"; two passes.
- Every piece works with a mouse, with touch (drag) and with tap-then-tap. Pieces are in `src/comeback/w-*.jsx`, lessons in
  `src/comeback/l-*.js`, the trail data and rules in `src/comeback/index.js`, the screens in `src/comeback/screen.jsx`.
- **Comeback meter**: first-try accuracy in the five areas now (bar) vs. at the start (thin mark); habits = rounds with no
  blanks. It never shows a mock score.
- **Mini mock**: 12 Kangaroo-style questions in 30 minutes (3/4/5 points, out of 48), weighted to the five areas; opens
  after 2 finished trails.
- **Weekly path**: for 4 weeks from the first start of v3.2 the hub's path line says "This week: Kangaroo Comeback · …"
  (word problems → spatial → logic → patterns & paths) and opens that week's trail; quests lean on that week's skills. Then
  the normal mix returns. The hub still has one main action (Start quest).
- **Training camp** shows the Kangaroo Comeback as one highlighted card at the top.
- **Parent corner › Mock tests**: type in scores from practice tests to track progress. They stay in this browser only (own
  local key: not synced, not in backups) and the player never sees them.
- **Bank**: 183 new original problems (levels 2–4, all 5-choice, each with a second, independent `verify()`) in
  `bank/families/70-72-*.mjs` with an `area` field, and 5 mini bosses in `bank/guardians-kc-*.mjs` (`cb: '<area>'`,
  never used in quests). Every new item was re-solved by independent solvers. Comeback items balance their answer letters
  with their own counters, so every older problem and guardian is byte-for-byte unchanged.
- Tests: `test/comeback-unit.mjs`, `test/comeback-e2e.mjs` (every trail, both sizes; a test-only `#cbtest` button marks a
  piece as done), `test/w-story.mjs`, `w-fold.mjs`, `w-logic.mjs`, `w-paths.mjs` (every piece with mouse, touch and tap).

## How a quest works (v3.1, after the review round)

- **One tap for "Why?"**: before Check he taps the strategy he used (Drew it, Made a list, Worked backwards, Tried the
  choices, Found a pattern, Used a rule, Other). Words are asked only after a wrong answer ("What will you check?", 3+
  words), on the guardian's final blow (4+ words), in the training camp and in the Contest Day review. The chip goes into
  the parent report.
- **Progress only goes forward on screen.** A first-try answer with no clue counts toward the next level (3 in a row).
  "Solved with help" (try 2-3, or any clue) is neutral. Two full misses in a row (every try wrong) step back one level,
  silently: the screens always show the highest temple and hearts he has reached (`progress.peak`).
- Each quest starts at his last level with a **warm-up** from one level below (ends after 2 clean solves, 4 at most).
- **Quest mix**: 40% this week's topic, 40% spiral review of earlier weeks, 20% weak spots. Missed and "solved with help"
  problems come back as **same-family twins** (new numbers and story) after about 1, 3 and 7 days; the first 1-2 problems of
  a quest can be these, with a small "Rematch" label.
- **Top bar**: a calm path-to-the-boss-door bar (no clock), rupees, temple + hearts, Pause. Pause holds sound on/off,
  "Navi, this looks wrong" (logged to the parent report) and ending early (parent PIN).
- **Guessing does not pay**: multiple choice has 2 tries, typed answers 3; rupees are 10 / 3 / 0. A wrong pick is crossed
  out with the note written for that exact choice.
- **Guardians**: the fight has no clock; landed hits stay (an escaped guardian comes back wounded); a guardian is never
  swapped; on the 3rd meeting Navi's first clue is free; every guardian has 4 number sets, so a rematch tests the method.
- **Mentor lessons** (3 minutes or less) open inside a quest when a new weekly topic begins or after 2 misses on one skill;
  each gives that mentor's item (shown in My progress).
- A speaker button reads the problem and the clues aloud (the browser's English voice).
- **Hub = one main action**: Start quest (on the weekly Contest Day, the big button is Contest Day), the path line with the
  weekly ring (3 quests a week, any days), the progress card and My progress. Training camp (with the 6 Contest Moves
  micro-lessons), Contest Day, the shop and the ocarina live in My progress; road and quest length in the parent corner.
- **Contest Day** opens at Level 2. AMC sprints grow from 10 questions / 16 min to 15 / 24 and 25 / 40 by mid-December;
  results show the personal best, the Honor goal (15 on a full AMC round) and the points lost to blanks; Kangaroo rounds
  are 24 questions scored /96 with no deduction. **Dampé's Race** (5 problems, 8 minutes, one try each) replaces the start
  of one quest a week.
- **Shop** (rupees): Goron and Zora tunics, a wooden shield, fairy colors. **Ocarina secrets**: if he plays one of the
  classic 6-note songs himself, the guide reacts and the first time gives a heart piece (the app never plays or shows them).

## Build

```
npm ci --registry https://registry.npmjs.org/      # react, react-dom, esbuild
node tools/build-bank.mjs --review                 # bank/ -> src/bankdata.js (checks every item), dist/bank-review.txt
node test/unit.mjs                                 # game rules, bank, migration, contest, path (all must pass)
node test/contest-unit.mjs && node test/shop-unit.mjs && node test/fuzz.mjs   # contest, shop/secrets, 120 simulated quests
node test/comeback-unit.mjs && node test/treasure-unit.mjs                      # Kangaroo Comeback, Secret Treasures
node tools/build.mjs                               # -> dist/ (index.html, bank-<id>.js, kit/, sw.js, icons)
node tools/preview.mjs                             # -> dist-preview/math-arena-preview.html (one self-contained file, <= 1.6M chars)
```
Browser tests (need Playwright + Chromium): `test/quest-e2e.mjs` (setup, a full quest with a guardian, both screen sizes),
`test/contest-e2e.mjs` (both Contest Day formats), `test/migration-e2e.mjs` (live-build save -> v3, backup/restore, offline),
`test/sandbox-e2e.mjs` (the quest inside a sandboxed preview frame with no storage), `test/kid-e2e.mjs` (camp, shop,
progress, ocarina, parent corner, reload + second tab, Contest Day on its day), `test/shots-v31.mjs` (the v3.1 tour: three
looks, pause menu, mentor lesson, wounded guardian, weekly race, parent tips).

## Layout

| Path | What it is |
|---|---|
| `src/app.jsx` | Screens and saving. `play.jsx` quest, `contest.jsx` Contest Day, `train.jsx` training camp, `parent.jsx` parent corner, `setup.jsx` first-run grown-up setup, `screens.jsx` hub / progress / end screens, `backup.jsx` backup + install help |
| `src/logic.js`, `session.js`, `path.js`, `contest.js`, `training.js` | Pure rules (unit-tested): leveling, picking problems and guardians, the Why? checks, reports, the weekly path to contest day, contest rounds |
| `src/skin.js`, `skinart.jsx`, `skin.css`, `scene.js`, `kit.js`, `music.js` | Looks (Parent corner > Settings > Look): **Hyrule** (default, fan art), **Starlit Grove** (the kit's original world, no outside characters) and **Classic** (the original starry look with Pip). Names, art, scenes and music change; problems never do |
| `src/store.js`, `tabs.js` | Saving under `mathArena.v3.*`, migration, backups; one tab plays a quest at a time |
| `bank/` | Problems as code. `families/*.mjs` (each family = one problem shape with several number sets, answers computed in code, most with an independent `verify()`), `guardians*.mjs`, `legacy.json` (the original 105). `BANK-GUIDE.md` is the authoring guide |
| `tools/` | `build-bank.mjs` (checks + encodes the bank), `build.mjs` (bundles the site), `preview.mjs` (the single-file preview), `build-kit.mjs` (packs the kit), `verify-export.mjs` (questions without answers, for independent solvers), `bank-stats.mjs`, `fig-preview.mjs` |
| `kit-src/` | The Hyrule kit as delivered (drop 2, incl. `fallback/` = Starlit Grove). Only the files the app uses are packed into `dist/kit/` |

## Saves and migration

- v3 saves under `mathArena.v3.*` (data, running quest, nickname, mute, keypad, last backup, migration record).
- On the first start it **copies** the live game's `mathArena.data.v1`, `.active.v1`, `.nickname`, `.muted` (and `.keypad`), reads
  the copy back and checks it matches, then records `mathArena.v3.migration`. The old keys are never changed or deleted.
  The old AI key (`mathArena.aiKey`) is copied to the family key `familyApps.anthropicKey.v1` only if that is empty.
- Parent corner > Backup: download a backup file, see "last backup N days ago", restore (it shows both dates and nicknames first).
  A small dot on the Parent button means a backup is due (7 days). If the browser refuses to save, a calm note says so.
- In a sandboxed preview (no storage) the game runs from memory and says "Preview mode: progress won't be saved here."

## The rules a problem must pass (build-bank.mjs)

4 hint texts (Navi asks one question per clue; 3 clues), a check prompt, 3 guide questions, tagged wrong answers with a
message, a worked solution, no answer leaks anywhere the player sees before solving, answers computed in code
(`verify()` re-checks most families another way). Each problem has a best contest strategy (`bank/strategies.mjs`):
Navi's plan clue names it and the report shows it.

**Numeric choices are sorted smallest to largest, like the real AMC.** To keep the right letter balanced over A-E (overall
and within each family), the builder may replace at most 2 authored wrong choices with made-up values on the other side of
the answer, written in the same style, at spread-out distances, and only for exact "how many / what is" questions. Made-up
values respect limits read from the question (angles below 180°, last digits 0-9, remainders below the divisor, ranges such
as "from 1 to 25", perimeters above every side). `dist/rank-swaps.json` lists the changed problems; every changed choice set
was re-solved by independent solvers.

## Credit

Fan art inspired by The Legend of Zelda: Ocarina of Time. Not affiliated with or endorsed by Nintendo. The kit's music,
the ocarina songs and every problem are original. Fonts: SIL Open Font License (see `kit/CREDITS.md`).
