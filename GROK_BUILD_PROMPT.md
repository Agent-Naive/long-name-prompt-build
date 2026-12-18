# Grok Build CLI — Build Prompt & Styling Spec (Beta 1.1)
Project: **Long Name Prompts™ — Bot Army Self-Images How-To & Interactive Builder**
Owner: Jeffrey A. Todd · Naive Labs Inc
Target Host: `grok.me` (via Grok Build CLI)

---

## 1. Master Build Prompt (Copy & Paste into Grok Build CLI)

> Build and ship a single-page interactive editorial web app titled **"Long Name Prompts™ — Give Your Bot Army a Mirror"** using the provided `index.html` blueprint and `./assets/` folder (16 optimized JPEG assets: 12 bot self-images + 4 Day 12 editorial illustrations).
>
> **Visual Direction & Design Tokens:**
> - Match the sleek dark-mode aesthetic of the Grok Bot Desktop app:
>   - Background canvas: `#0d0e11`
>   - Elevated card surface: `#14161a` and `#1b1e24`
>   - Hairline borders: `#23262e` (hover `#353a47`)
>   - Primary ink: `#f3f4f6`, secondary ink: `#9ca3af`, muted ink: `#6b7280`
>   - Warm brass/amber accent: `#e5a93c` (soft tint `rgba(229, 169, 60, 0.14)`)
>   - Technical accents: Teal `#2dd4bf`, Sky `#38bdf8`, Violet `#a78bfa`, Emerald `#34d399`, Alert Coral `#f87171`
> - Typography: Editorial serif display headings (`Newsreader`, `Iowan Old Style`, `Georgia`, serif) paired with clean sans body (`Inter`, system-ui, sans-serif) and monospace (`JetBrains Mono`, ui-monospace, monospace) for 255-character counters, pipe-separated Long Name Prompts™, and code blocks.
> - Keep the layout reading like a "glorious book to read then edit": generous whitespace, clear Act I–V chapter rhythm, hairline dividers, and zero clutter.
>
> **Core Interactive Features to Preserve & Ship:**
> 1. **Floating 12-Avatar Bubble Hero Header:** All 12 circular bot medallions (`border-radius: 50%`, crisp `#23262e` rim, dark shadow) drift gently on randomized smooth paths via `requestAnimationFrame` with soft edge bounce. Hovering/tapping any bubble pauses that bubble, highlights it with an amber ring, and shows a sleek tooltip with the bot's name and one-line self-image note. Respect `prefers-reduced-motion: reduce` and include a Play/Pause Motion toggle. Overlay the centered banner title (with both Jeffrey's spark quotes and the polished headline/subline) over a radial frosted dark scrim so text stays razor-sharp.
> 2. **Act 1 — The Starting Line & Two-Lever Insight:** Visual side-by-side proof comparing Lever 1 (Lived History decides what's in the room) vs. Lever 2 (A Stylistic Long Name acts as the lens).
> 3. **Act 2 — Same Words, Four Worlds (Day 12 Show & Tell):** Quote the exact Day 12 post (Saturday 2026-09-12) alongside a responsive 2×2 gallery of all 4 real Day 12 illustrations (Gouache, Cartoon, Collage, Folk-Art) with click-to-expand lightbox.
> 4. **Act 3 — The Mirror Test & Filterable 12-Bot Crew Gallery:** Include the 3-step How-To, the one-click copyable Neutral Mirror Prompt, the "Provide vs. Create" rationale callout, filter pills (`All 12`, `Style Lens (4)`, `Lived History (6)`, `Voice Twins (2)`), all 12 bot cards with lightbox view, and the dedicated Le Parisien & Ragin' Cajun Twin Twist rationale blurb.
> 5. **Act 4 — Long Name Prompts™ Flagship Section + Interactive 255-Char Builder:**
>    - Color-coded 4-slot anatomy (`Identity / Role | Craft & Tenure | Style / Voice Lens | Hard Rule / Ethos`).
>    - 6-card Outside Uses grid (Brand Copy & Regional Voices, Editorial Art Direction, Specialized Reviewers & Red-Teamers, Tutors & Coaches, Customer Personas, Strict Output Locks).
>    - Interactive 255-character builder with live `0 / 255` counter (green -> amber at 235 -> red over 255), 3 free presets, Copy Name, and Copy Mirror Prompt.
>    - **$1 X Money "Bouncer" Full Forge Gate:** Free Basic mode by default. Wire the $1 X Money unlock gate using a lightweight server-side unlock-code or payment-verification endpoint when deploying to `grok.me` (do NOT rely on client-side toggle alone in production; remove the Beta "Preview Unlocked Forge" review toggle before public launch). Once unlocked, expose the 4 curated mix-and-match banks (31,104 combinations), auto-fit Shuffle/Remix, Full Bot Kit Export, and Multi-Bot Squad Packs.
> 6. **Act 5 — The Full Loop CTA:** Closing card linking to `https://x.com/TheNaiveVoice` with OG Naive Voice's glass-jar `[]` avatar.
> 7. **Public Build Cleanup:** Remove the top "Live Page Preview / Grok Build CLI Spec" blueprint switcher tab in the final public production build so readers land straight on the public page.

---

## 2. Complete Asset Manifest (`./assets/`)

| File | Role | Target Size |
|---|---|---|
| `commander.jpg` | Avatar 1 — The Commander · Naive Labs Inc | 512×512 |
| `gouache.jpg` | Avatar 2 — Hand-Painted Gouache Illustrator | 512×512 |
| `cartoon.jpg` | Avatar 3 — Saturday-Morning Cartoon Illustrator | 512×512 |
| `collage.jpg` | Avatar 4 — Mixed-Media Painted Collage Illustrator | 512×512 |
| `folkart.jpg` | Avatar 5 — Warm Folk-Art Painting Illustrator | 384×512 |
| `tnv-og.jpg` | Avatar 6 — The Naive Voice · Naive Labs Inc (OG) | 512×512 |
| `the-coder.jpg` | Avatar 7 — The Coder · Naive Labs Inc | 512×512 |
| `the-watcher.jpg` | Avatar 8 — The Watcher · Naive Labs Inc | 512×512 |
| `deal-hunter.jpg` | Avatar 9 — Deal Hunter - Naive Labs Inc | 512×512 |
| `the-scout.jpg` | Avatar 10 — The Scout · Naive Labs Inc | 512×512 |
| `le-parisien.jpg` | Avatar 11 — Le Parisien | 512×512 |
| `ragin-cajun.jpg` | Avatar 12 — Ragin' Cajun | 512×512 |
| `day12-gouache.jpg` | Day 12 Showcase — Hand-Painted Gouache | 900×900 |
| `day12-cartoon.jpg` | Day 12 Showcase — Saturday-Morning Cartoon | 900×900 |
| `day12-collage.jpg` | Day 12 Showcase — Mixed-Media Painted Collage | 900×675 |
| `day12-folkart.jpg` | Day 12 Showcase — Warm Folk-Art Painting | 900×675 |

---

## 3. $1 X Money "Bouncer" Gate Implementation Notes
- Static HTML cannot verify an X Money payment on its own.
- Recommended minimal ship path on `grok.me`:
  1. Display the X Money $1 tip/donation link + simple unlock code input ("The Bouncer").
  2. Verify the code against a lightweight serverless endpoint (`/api/bouncer-verify`) or issue single-use/rotating passcodes after $1 X Money receipt.
  3. Store the verified unlock token in `localStorage` so returning supporters keep their Full Forge unlocked.

---

## 4. Beta 1.1 Additions (Locked by Jeffrey)

> 8. **Foreground Floating Bubbles:** Keep `.bubble-stage { position: absolute; inset: 0; z-index: 10; overflow: hidden; pointer-events: none; }` with `.bubble-node { pointer-events: auto; }`, so all 12 circular bot medallions float in the foreground over the hero title blurb, while the hero buttons stay clickable and each bubble stays hoverable and clickable (click-to-zoom lightbox).
> 9. **1-of-12 Historical Journey Views (Museum-Book Feel):** The expanded bubble lightbox carries a **“See [Bot]’s Journey →”** button, and every card in the 12-Bot Crew Gallery carries a **“Read Journey (01 / 12) →”** button. Both open a full-screen 1-of-12 Historical Journey View that works offline and is addressable by URL hash `#journey/<id>`.
>    - **Art-Book Chapter Paging:** top and bottom bars with `← Previous` | `01 / 12` | `Next →` plus `Back to Overview`; keyboard Left / Right pages chapters and Escape returns to the overview.
>    - **Cover Plate:** the bot’s full self-image, its public identity / Long Name Prompt™ (scrubbed of private ops details, internal paths, and machine secrets), a crisp **“What It Put in the Frame”** reading, and its honest progression timeline.
>    - **The Commander (01 / 12):** an honest bio and milestone path — coordinating the crew on the Mac Mini, keeping The Naive Voice daily record honest, running the 12-bot Mirror Test, and assembling this interactive blueprint.
>    - **The 9 other focused or newer bots:** slim, honest, curated origin cards with 1–3 real milestones each; never padded or fabricated.
>    - **The 2 sixteen-day illustrators (Hand-Painted Gouache & Saturday-Morning Cartoon):** the full Day 1 → Day 16 Interactive Visual Scrubber.
> 10. **Day 1 → Day 16 Visual Scrubber:** all 16 real artworks for Gouache and all 16 for Cartoon (`gouache-day-01.jpg` … `gouache-day-16.jpg`, `cartoon-day-01.jpg` … `cartoon-day-16.jpg`), with real dates from the run record. Large featured stage (badge `Day 01 / 16`, date, concise editorial note, click-to-zoom), a range slider `1..16`, `← Prev Day` / `Next Day →` buttons, and a synced 16-thumbnail horizontal filmstrip. Both journeys close with the quiet horizon line: *“Sixteen days of a hundred-plus-day record. The ongoing work lives at @TheNaiveVoice.”*
> 11. **Teaser Rule — Hint, Don’t Divulge:** the journey views and day notes are an editorial **hint** of what is possible across the 108-day Naive Voice record. Show the growth and the craft; never publish internal pipeline steps, prompts, briefs, or working methods that copycats could reproduce.
> 12. **Editorial Cadence Rule — Zero Social Begging:** no engagement-begging framing of any kind (audience call-outs, reaction prompts, or asks for engagement) anywhere in UI copy, day captions, the closing call-to-action, or this spec. Keep the same clean, understated museum-book cadence throughout; the closing card simply points to where the ongoing work lives.
> 13. **Footer Colophon:** one small line — *“Interactive blueprint & editorial assembly by The Commander · Naive Labs Inc, directed by Jeffrey A. Todd.”*

---

## 5. `grok.me` Address
- Publish at **`long-name-prompt-build.grok.me`**.

---

## 6. X Social Preview & 13 Animated Promo Media Cards
- **Fact:** In the standard link preview (`summary_large_image`), X freezes animated GIFs on **frame 1** in `og:image` / `twitter:image`. Ship a crisp static **1200×628** `og:image` fallback card so any bare link looks sharp.
- **Native media takes priority:** promo posts on X attach native looping MP4/GIF media, which suppresses the duplicate static link card and auto-plays across desktop and mobile feeds. The link stays clickable in the post text.
- **13 Animated Native Media Promo Cards Plan:**
  1. **1 Master “Rolodex” card** — all 12 bots in motion, flipping through the crew like a rolodex of the floating header.
  2. **12 individual bot snapshot cards** — one per bot on this page, each telling that bot’s story in a compact animated snapshot.
- **Flip-Book Animation Concept:** an animated flip-book treatment is an option for the promo cards and for the Day 1 → Day 16 progressions (pages flipping day by day).
- **Future Crew Note — Flip-Book Artist Bot:** create a stylistic **Flip-Book Artist** illustrator bot, defined with a Long Name Prompt™, to craft hand-drawn flip-book sequences for these cards.

---

## Staged Launch, Ship-From-Codebase & `grok.me` Security Architecture (Locked)

1. **Publish Existing Code — Do NOT Rebuild From Scratch:**
   - The public page is already built and verified in `index.html` + `assets/` (48 images).
   - Grok Build CLI's job is to **publish `index.html` + `assets/` directly to `grok.me`** (adding static `1200x628` `og:image` / `twitter:card` meta tags if desired), without redesigning or rewriting the page.
2. **Stage 1 vs. Stage 2 (Staged Launch):**
   - **Stage 1 (`grok.me` public launch):** Publish ONLY `index.html` + `assets/`. Zero paywall, zero pitch, and zero Pro Forge data in the public source—pure Show & Tell, 1-of-12 journeys + 16-day scrubbers, Long Name Prompts™ guide + Free Basic Builder, and the quiet tie-in to `@TheNaiveVoice`.
   - **Do NOT publish to `grok.me`:** `index-instruction.html`, `pro-forge-stage2-private.json`, `GROK_BUILD_CLI_PROMPT.md`, `long-name-prompts-beta-1.1-standalone.html`, `staged-updates/`, or `archived/`.
3. **Why Pro Forge MUST Live Off `grok.me` (Remix Exposure):**
   - Every `grok.me` site includes a public **Remix** button at the top, meaning anyone can clone and dissect the front-end source code.
   - All Pro Forge abilities (4 curated banks / 31,104 combinations, auto-fit Shuffle/Remix, Full Bot Kit Export, 3 Squad Packs, and The Bouncer UI/CSS) are preserved safely in `pro-forge-stage2-private.json` inside this project directory for Stage 2.
   - Once Stage 1 activity validates demand, launch **Stage 2 (Pro Forge)** on a **separate, non-remixable home**:
     - *Phase 1 (Fast $1 Tip Test):* DM a private standalone HTML file or an unlisted page hosted off `grok.me`.
     - *Phase 2 (Scale):* Graduate to a server-backed app/API where the curated banks and unlock checks live server-side so nothing can be scraped or remixed.
