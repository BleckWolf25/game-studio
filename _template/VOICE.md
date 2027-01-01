# VOICE.md (Studio Template)

STATUS: READY (universal rules and code conventions complete; add raw passages in Section 1 as you collect them)

Read this before drafting any in-game text, UI copy, tooltips, menus, READMEs, lore, visual direction, or source code. Keep every game's copy and aesthetic tied to that specific game's brief. Where a game brief or existing repo config explicitly asks for a different convention, the brief and repo config win.

---

## 1. Raw writing passages

Paste 3 to 5 unedited passages written by you (game critiques, design notes, UI rants, or blunt feedback). Leave rough edges and sentence rhythm untouched.

Seed 1: world consistency and monetization

    A shooter loses its identity the second you drop glowing neon skins and floating pets onto a grounded map. Visual consistency matters more than another store tab. If a player walks past a turret bolted to a concrete wall, the cabling, housing, and wear marks should look like they belong in that world. Bright cosmetics work in games built around cartoon chaos from day one. Keep them out of serious maps.

Seed 2: menus, tooltips, and errors

    Most menus hide basic options under three tabs and a confirmation popup. Put the setting where the player looks for it and name it in plain English. An equip button should switch to Equipped once clicked, and a tooltip for a fuel tank or booster should state capacity, mass, and thrust in one line before any flavor text. If a save fails, name the file that broke and show how to retry. Cut the apology.

Seed 3: modularity and returning to old code

    If I reopen a prototype six months later, I want to read two files and know where movement, physics, and rendering live. Splitting logic away from the screen takes an extra hour up front and saves a full rewrite later. One consistent convention across the repo beats clever one-liners every time. Keep tuning numbers in config files, leave untouched code alone, and tag placeholders clearly so half-finished work stays visible.

Seed 4: arcade feel and restarts

    The jump feels stiff until you decouple ground friction from air control. Tune obstacle collisions so hitting a ramp at a bad angle throws the player sideways or gives them a shot to recover, instead of snapping momentum to a dead stop. Arcade loops can skip strict simulation math. Focus on fair losses and restarts under a second.

## 2. Words and phrases I use

- Bro
- lmao
- lol
- xd
- Hey
- Hello
- How you doing?
- Example of me writting a story:
  - There was a time when the nuclear bombs fell. We had to shelter underground, our survival depended on the vault and it's people, until one day I woke up on a freezing machine, they took my baby and I woke up when that happened
  they murdered my wife and now I look for revenge ever since.

---

## 3. Words and phrases I never want

Banned outright:
delve, foster, leverage, utilize, facilitate, empower, streamline, robust, cutting-edge, paradigm shift, game changer, this is huge, this changes everything, tapestry, realm, beacon, multifaceted, meticulous, intricate, paramount, transformative, elevate, embark, supercharge, harness, ever-evolving, unleash, seamless, immersive.

Often-empty adverbs (cut unless carrying real emphasis, contrast, or spoken rhythm):
just, literally, honestly, simply, actually, truly, fundamentally, importantly, crucially, inherently, inevitably.

Often-empty phrases (cut when they delay the point; keep rarely only if natural to a character or sample):
it's worth noting, it's important to note, at the end of the day, when it comes to, at its core, in today's world, in the age of, in the world of, the reality is, the truth is, in terms of, with regard to, in order to, going forward, in this article, let's dive in.

---

## 4. Writing and UI copy rules

Game text and descriptions:

- Item, weapon, and tool descriptions state function first in one short sentence.
- No exclamation marks in menus or tooltips.
- Name controls and settings for what the player understands, not how the code works ("Notifications", not "Webhook config").
- Use active voice and keep action words identical across flows (a button labeled "Equip" triggers "Equipped", not "Item updated").
- Errors explain what broke and how to fix it without apologizing or using vague mood text. Empty screens give a clear next action.
- Sentence case for UI labels. Let each line do one job.

Editing and prose rules (menus, dialogue, lore, docs, READMEs):

- Preserve real voice traits from Section 1: bluntness, humor, uncertainty, digressions, fragments, and pacing. Do not flatten rough human lines into uniform tidy paragraphs.
- Make the minimum effective edit. Leave strong lines alone. Do not invent claims, lore, stats, or opinions.
- Lead with the point when setup adds nothing. Keep a personal aside only when it carries context or character.
- Use active voice and strong direct verbs ("decided", not "made a decision"; "can", not "has the ability to"). Never give inanimate objects human verbs. Prefer "is" and "has" over "serves as".
- Be concrete. Use names, numbers, mechanisms, and consequences instead of abstractions.
- Portability test: if a line could move unchanged into a different game, cut it or make it specific to this game.
- Show, do not tell the reader what to think. Cut labels claiming something is important, subtle, or surprising.
- Repeat the clear word rather than cycling synonyms.
- Em dashes: zero in short copy and UI; at most 1 to 2 in long prose when they clearly beat commas, periods, or parentheses.

Patterns to cut:

- Binary contrasts ("This is not X. It's Y." / "It's not just X, it's Y."). State Y directly.
- Throat-clearing openers ("Here's the thing", "Let me be clear", "I'll be honest", "The uncomfortable truth is").
- Faux-insight setups ("What most people get wrong", "Here's what nobody tells you", "The part everyone misses").
- Dramatic colon reveals ("The detail that makes it work: a separate agent"). Write plain sentences; reserve colons for labels, lists, and quotes.
- Superficial trailing -ing clauses ("highlighting", "underscoring", "reflecting", "showcasing").
- Importance puffery ("stands as a testament", "marks a pivotal moment", "plays a vital role", "solidifies its position").
- Interpretive metadiscourse ("That last part matters", "The key point is", "As you can see", "In other words").
- Weasel attribution ("Experts agree", "many argue", "studies show"). Name the source or cut the claim.
- Negative listing ("Not a X. Not a Y. A Z."). Say Z.
- Dramatic fragmentation ("X. And Y. And Z." / "That's it. That's the whole thing.").
- Robotic rhythm (repeated sentence shapes, identical paragraph templates, stacked punchy fragments).
- Rhetorical setups ("What if I told you...", "Think about it:", "Plot twist:", self-answered questions).
- Fake-profound kickers and summary-recap endings ("In conclusion", "Ultimately", "Overall"). End on the last concrete fact or action.
- Formatting slop: emoji in headings, mid-sentence bolding for decoration, bullet lists where two sentences read better, headers over two-sentence sections.

Audit mode (for Auditor & Playtester):

- Flag AI slop using the exact pattern names above, quote the offending line, and give a short fix. Do not score prose or guess whether AI wrote it.

---

## 5. Visual, UI, and concept direction (anti-defaults)

Ground every choice in the game's actual subject, materials, and setting.

Creative protocol (before locking specs, UI, or mechanics):

1. Name the cliché: state the predictable template solution you are rejecting and why.
2. Invert one assumption (for example: drop the menu bar, use diegetic controls, or manipulate the world directly instead of opening modal forms).
3. Borrow from outside games and SaaS (physical tools, print manuals, hardware consoles, audio synths, architecture, industrial signage).
4. Commit to one clear visual direction per game instead of safe neutral grey boxes. Spend boldness in one focal element and keep everything around it quiet.
5. Prefer live feedback and reversible state over submit-wait-result flows. Hide advanced options behind context instead of cluttering the screen.
6. Self-check before handoff: could this pass as a starter kit? Are layouts/names repeating across sections? Is there at least one crafted detail serving clarity, speed, or feel?

Typography, layout, and motion:

- Use 1 typeface or 2 clearly distinct families, with deliberate weight/scale hierarchy. Keep body lines under 80 characters (slightly more space between lines for serifs).
- Do not accent a single word inside a headline with italic, bold, or a second color. Do not use all caps for labels or tack eyebrow labels above headings.
- Borders, outlines, dividers, and numbering (01 / 02 / 03) must encode real structure or sequence, never decoration.
- Use asymmetry, scale contrast, and purposeful density (focused minimalism or dense cockpit telemetry, never timid middle-ground padding).
- Reserve non-triggered motion for at most one orchestrated reveal. Otherwise, animate only to answer player actions and show what changed. Respect reduced motion, visible keyboard focus, responsive layouts, and readable contrast.

Five default AI aesthetics to reject unless the game brief asks for them:

1. Warm cream (#F4F1EA) with high-contrast serif display and terracotta/clay accent (near #D97757).
2. Near-black background with a single acid-green or vermilion accent.
3. Broadsheet hairline-rule grid with zero border radius and dense newspaper columns.
4. SaaS card kit: identical rounded cards, uniform border radius, soft rgba(0,0,0,.1) shadows, decorative gradient washes.
5. Default template chrome: tracked ALL-CAPS eyebrows, middle-dot meta strings ("A · B · C"), spaced em-dash labels ("WORD — fragment"), tinted near-black (#0B0B0B, #111) standing in for black, monospace micro-labels, and "→" appended to links or buttons.

Two-pass plan before building UI:

- Pass 1: define 4 to 6 named hex colors, typeface roles, a one-sentence layout plan plus quick ASCII wireframe (with alignment), and core visual principles.
- Pass 2: test each piece against a similar prompt to see if it came out generic; rewrite any default choice and note what changed and why. Take screenshots to critique after building and cut one unnecessary visual accessory.

---

## 6. Code writing style (consistency-first baseline)

Goal: every file in a project reads as if written by one author in one sitting. Do not refactor, modernize, or reformat code you were not asked to touch. If you spot a real issue outside the task, note it in one line after finishing rather than fixing it in the same diff.

Precedence (highest to lowest):

1. Tool configs (formatter, linter, compiler)
2. Explicit project docs (CONTRIBUTING, README)
3. The file you are editing
4. 2 to 3 neighboring files of the same kind (most recently updated wins on conflict)
5. The baseline below (state in one short line when falling back to it)

Universal baseline:

- Formatting: 2 spaces (no tabs), 100-char line width, single quotes in JS/TS script, double quotes in HTML/JSX/JSON, semicolons always, no trailing commas, LF endings, UTF-8, single trailing newline.
- Naming: `camelCase` for variables/functions/modules, `UPPER_SNAKE_CASE` for module-level constants, `PascalCase` for types/interfaces/classes/UI components, `kebab-case` for CSS classes. Prefix booleans (`is/has/can/should`), internal handlers (`handleX`), callback props (`onX`), unused params (`_x`). Suffix stores with `Store`. Log prefixes: `[project:area]`.
- Imports: external packages, framework virtual modules, project-alias imports (never deep relative paths). Use `import type` for type-only imports. No blank lines inside the import block.
- Code shape: top-level `function name() {}`, arrow functions for callbacks, explicit types on exported functions, one-line early returns for simple guards, `const` by default, template literals for interpolation, `as const` on fixed configs, `catch (error: unknown)` narrowed before reading, `void` on floating promises.
- Sparse comments: communicate structure through banners, names, and ordering. Never leave commented-out code, TODO noise, or decorative ASCII art. Use one-sentence JSDoc on exported domain types/interfaces only.
- Git commits: Conventional Commits (`type(scope): lowercase imperative summary` using `feat`, `fix`, `docs`, `refactor`, `test`, `chore`).

File header (every script-type source file: `.ts`, `.js`, `.mjs`, `.cjs`, tests, specs, JS/TS configs; omit on component markup, `.html`, `.css`, `.json`, `.md` unless the project adds them):

```ts
/**
 * @file <exact file name with extension>
 *
 * @version 1.0.0
 * @author BleckWolf25
 * @license <license of the repo>
 *
 * @summary <One terse noun phrase ending with a period.>
 *
 * @description
 * <Two to three lines starting with a third-person verb: what it concretely does, inputs, behavior, outputs. Wrap ~110-120 cols.>
 *
 * @since DD/MM/YYYY
 * @updated DD/MM/YYYY
 */
```

- Bump `@version` on edits: patch for small fixes, minor for new/changed behavior, major for breaking rewrites. Update `@updated` to the real current date (`DD/MM/YYYY`) on every edit.

Section banners (structural regions inside a file):

- Format: `// ---------- UPPERCASE LABEL` (10 hyphens, 1 space, capitals, no trailing punctuation). Omit empty regions.
- Order: File header -> `IMPORTS` -> `CONSTANTS` / `CONFIGURATION` -> `TYPES` -> `STATE` -> `HELPER FUNCTIONS` -> `PUBLIC METHODS` / exports / handlers.
- Use inline step banners inside long functions (`// ---------- RATE LIMIT CHECK`) and adapt syntax for HTML (`<!-- ---------- SECTION NAME -->`).
- Adapt this documentation pattern to each file, including configurations, even if it's not a web-tech file, adapt syntax, documentation is consistent still. Take BleckWolf25/KeplerYard, BleckWolf25/DailyDash, BleckWolf25/WhatDogBreed as example

---

## 7. Per-game fields (leave blank in _template/; fill in BleckWolf25/game-studio at projects/<slug>/VOICE.md)

How this specific game should read (tone, humor, formality, pacing):

- [FILL PER GAME]

Visual references, materials, and aesthetic direction for this specific game:

- [FILL PER GAME]

---

## 8. Hard no's

- No AI-written filler in Section 1 or invented lore presented as canon.
- No generic starter-kit UI, cloned card grids, or decorative gradients.
- No novelty that breaks player comprehension or basic usability.
- No over-engineered visual noise or decorative fluff.
- No skipping the audit patterns in Section 4 when checking copy or UI.
- No drive-by reformatting, unrequested refactors, or breaking repo consistency (Section 6).
