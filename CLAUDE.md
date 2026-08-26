# CLAUDE.md

Guidance for Claude Code and other AI agents working in this repository.

## What this repo is

**Taste Skill** is a library of portable **Agent Skills** — prompt files that upgrade the frontend
design output of AI coding agents ("anti-slop"). Some skills produce code, others produce
reference *images* only.

**There is no application code here.** No `package.json`, no build, no test suite, no CI, no lint.
The deliverable is Markdown. A "feature" is a rule added to a `SKILL.md`; a "bug" is a rule an
agent skims past or a directive that produces bad UI. Do not go looking for a build step, and do
not invent one.

Consumers install skills with the [`npx skills add`](https://github.com/vercel-labs/agent-skills)
CLI, which scans the `skills/` folder of the repo:

```bash
npx skills add https://github.com/Leonxlnx/taste-skill
npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"
```

Skills are also usable by copying a `SKILL.md` into a project or pasting it into a conversation,
and the repo doubles as a Claude Code plugin via `.claude-plugin/`.

## Layout

```
skills/<folder>/SKILL.md    the skills themselves — one file per skill, self-contained
skills/llms.txt             one-line summary index of every skill (hand-maintained)
skill.sh                    bash registry: skill key -> SKILL.md path
.claude-plugin/             plugin.json + marketplace.json (Claude Code / VS Code marketplace)
.github/copilot-instructions.md   condensed anti-slop rules Copilot reads automatically
research/                   background research that informed the skills (laziness/)
scripts/*.mjs               ad-hoc Node + sharp image processing for README assets
assets/, examples/          README imagery (banner, buttons, sponsor logos, example screenshots)
README.md, CHANGELOG.md     user-facing docs; both list skills and must stay in sync
```

## Anatomy of a skill

Every skill is exactly one file: `skills/<folder>/SKILL.md`, with YAML frontmatter and a Markdown
body.

```markdown
---
name: design-taste-frontend
description: Anti-slop frontend skill for landing pages, portfolios, and redesigns. ...
---

# Skill Title
...
```

Only two frontmatter keys are used anywhere in the repo: `name` and `description`. Do not add
others without a reason.

**`name` is the install name, and it is usually NOT the folder name.** This trips people up
constantly — the `--skill` flag takes the `name:` value, not the directory.

| Folder | Install name (`name:`) | Role |
| --- | --- | --- |
| `taste-skill` | `design-taste-frontend` | **Flagship.** v2 (experimental), 1200+ lines. The default skill. |
| `taste-skill-v1` | `design-taste-frontend-v1` | **Frozen.** Original v1, kept for backward compatibility. |
| `gpt-tasteskill` | `gpt-taste` | Stricter GPT/Codex variant. Python-simulated randomization, AIDA structure, GSAP. |
| `image-to-code-skill` | `image-to-code` | Generate reference images, analyze them, then implement to match. |
| `redesign-skill` | `redesign-existing-projects` | Audit-first upgrades to existing UI. |
| `soft-skill` | `high-end-visual-design` | Calm, expensive, soft premium look. |
| `minimalist-skill` | `minimalist-ui` | Editorial / Notion-Linear register. |
| `brutalist-skill` | `industrial-brutalist-ui` | Swiss type, extreme contrast, mechanical. |
| `output-skill` | `full-output-enforcement` | Anti-truncation, anti-placeholder enforcement. |
| `stitch-skill` | `stitch-design-taste` | Google Stitch rules; emits a `DESIGN.md` design system. |
| `imagegen-frontend-web` | `imagegen-frontend-web` | **Images only.** Website comps, one image per section. |
| `imagegen-frontend-mobile` | `imagegen-frontend-mobile` | **Images only.** Mobile screens and flows. |
| `brandkit` | `brandkit` | **Images only.** Brand-guideline boards and identity systems. |

`skills/stitch-skill/DESIGN.md` is not a second skill — it is a worked example of the artifact
`stitch-design-taste` is meant to produce.

### Skills are self-contained

A skill must work when its single file is pasted into a chat window with no repo around it. No
cross-file includes, no relative links to other skills, no shared partials. Duplication between
skills is deliberate and acceptable; consolidation would break portability.

## Adding or renaming a skill

A new skill is not done when `SKILL.md` exists. Register it in **all four** places or it will be
half-visible to users:

1. `skills/<folder>/SKILL.md` — frontmatter `name` + `description`.
2. `skills/llms.txt` — one line, keyed by folder name.
3. `skill.sh` — an entry in the `SKILLS` associative array.
4. `README.md` — a row in the implementation-skills table or the image-generation table, plus a
   bullet in "Which one should I use?".

Then add a `CHANGELOG.md` entry.

Keying is *almost* consistent: `llms.txt` and `skill.sh` use **folder names**, with one legacy
exception — `gpt-taste` is keyed by its install name while its folder is `gpt-tasteskill`. Follow
the folder-name convention for anything new; do not "fix" the existing `gpt-taste` key, as scripts
and docs reference it.

Renaming a `name:` value is a **breaking change** for installed users. Batch it into a called-out
release rather than doing it inline.

## Editing existing skills

**`skills/taste-skill-v1/` is frozen.** Its entire reason to exist is exact backward compatibility
for users who pinned it. Do not improve it, restructure it, or port v2 rules into it. Fix it only
for outright factual errors (a past commit corrected a `LAYOUT_VARIANCE` → `DESIGN_VARIANCE` typo;
that is the bar).

**`skills/taste-skill/SKILL.md` is the flagship** and gets most of the churn. Its section numbering
(§0 through §14, plus Appendix A/B/C) is referenced by the CHANGELOG, by README, and by
cross-references inside the file itself. Add subsections (`4.12`, `9.H`) rather than renumbering.
Its current shape:

| Section | Contents |
| --- | --- |
| §0 Brief Inference | Read the room; declare a one-line "Design Read" before generating. |
| §1 Three Dials | `DESIGN_VARIANCE` / `MOTION_INTENSITY` / `VISUAL_DENSITY`, baseline **8 / 6 / 4**. |
| §2 Brief → Design System Map | When to reach for an *official* package (Material, Fluent, Carbon, Polaris, Primer, GOV.UK, USWDS, Radix, shadcn) vs. a labeled aesthetic. |
| §3 Architecture | Stack defaults: Tailwind v4, Motion (`motion/react`), Phosphor/HugeIcons/Radix/Tabler. |
| §4 Design Directives | Typography, color, layout, materiality, density, theme lock. |
| §5 Context-Aware Proactivity | Canonical GSAP skeletons: sticky-stack, horizontal-pan, scroll-reveal stagger. |
| §6 Performance & A11y | Transform/opacity only, reduced motion, dark mode, CWV targets. |
| §7 Dial Definitions | Technical reference for the 1-10 scales. |
| §8 Dark Mode Protocol | Token strategy, parity requirements. |
| §9 AI Tells | The forbidden-pattern list. **§9.G is the em-dash ban.** |
| §10 Reference Vocabulary | Named patterns the agent should recognize. |
| §11 Redesign Protocol | Greenfield / Preserve / Overhaul detection, audit-first. |
| §12 Block Library | A **contract only** — see below. |
| §13 Out of Scope | Dashboards, data tables, wizards, code editors, native mobile, realtime collab. |
| §14 Pre-Flight Check | ~40-box hard checklist run before output. |

**§12's `skills/taste-skill/blocks/` directory does not exist yet.** The section specifies the
schema (required frontmatter with `dial_compatibility`, `when_to_use`, `not_for`, `stack`; eight
required body sections) for blocks to be added iteratively. If you implement blocks, follow that
schema exactly — one block per file, standalone, passing §14.

**New rules go in the pre-flight check too.** A rule stated in §4 or §9 but absent from §14 gets
skimmed past. That is the failure mode v2 was written to close, and it is the single most useful
thing to verify when adding a directive.

## Shared vocabulary

Consistency of these terms across skills matters more than prose polish:

- **The three dials** — `DESIGN_VARIANCE` (symmetry → chaos), `MOTION_INTENSITY` (static →
  cinematic), `VISUAL_DENSITY` (airy → packed). All 1-10, baseline `8 / 6 / 4`. Used by
  `taste-skill`, `taste-skill-v1`, `image-to-code-skill`, both `imagegen-*` skills, and described
  in words by `stitch-skill`. Never introduce a fourth dial or an alternate name.
- **Tells** — the specific artifacts that mark output as AI-generated (em-dashes, section-number
  eyebrows, "Jane Doe" content, decorative status dots, div-based fake screenshots, AI-purple
  gradients, Inter + slate-900). New bans are phrased as Tells.
- **Anti-slop** — the project's framing for the whole effort.
- **Pre-flight / checklist** — the terminal gate before an agent emits output.

Rules are written as hard binaries, not preferences. Production testing showed agents ignore
"use sparingly" and obey "zero". Match that voice: imperative, specific, and where possible
mechanically checkable (`count ≤ ceil(sectionCount / 3)` beats "not too many").

## Em-dash discipline

`skills/taste-skill/SKILL.md` §9.G bans the em-dash (`—`) and separator en-dash (`–`) outright in
*generated pages*. The file's own prose was also purged (177 → 6 in one commit).

When editing `skills/taste-skill/SKILL.md`, write ` - `, never ` — `. Four of the five remaining
em-dashes in that file are the character quoted inside the rule text itself and must stay; the one
at line 178 is a stray that slipped through and can go.

Other skills (`stitch-skill`, `imagegen-frontend-web`, `redesign-skill`, and this file's siblings)
still contain em-dashes freely. That is fine — the ban is a taste-skill rule about agent output,
not a repo-wide style rule. Do not launch a repo-wide purge.

Emoji in generated code, markup, and visible text is banned outright by `gpt-tasteskill`,
`minimalist-skill`, `stitch-skill`, and `taste-skill-v1`; `taste-skill` §3.D discourages it by
default with an explicit user-request override. Keep that asymmetry — it is deliberate.

## Docs to keep in sync

Any skill change ripples outward. Before finishing, check:

- **`README.md`** — the two skill tables (folder, install name, description), the "Which one
  should I use?" bullets, and the "Updating from the previous version" section.
- **`skills/llms.txt`** — the one-line summary must still describe the skill accurately.
- **`CHANGELOG.md`** — new entries go under `## [Unreleased]`. The file uses "SemVer-ish
  discipline": experimental pre-releases iterate freely, stable releases lock the API. taste-skill
  v2 is explicitly **experimental** and converging on v2.0.0 stable; breaking changes are batched
  and called out at that cut.
- **`.github/copilot-instructions.md`** — only if a change alters the top-level manifesto.
- **`.claude-plugin/plugin.json` / `marketplace.json`** — version bumps and description changes.
  Both currently sit at `1.0.0`.

## Verification

There is nothing to run. Verification is reading and manual generation:

- Re-read the diff as an agent would skim it. Is the new rule findable, binary, and in §14?
- Confirm frontmatter is valid YAML and `name` matches every registry entry.
- For substantive taste-skill changes, generate a page or three with the modified skill and hunt
  for Tells. The CHANGELOG history shows this is the actual process
  (`feat(skill): round-5 hardening from test-13/14/15 + test-16/17/18`) — rounds of generation,
  analysis of what leaked through, then hardening.
- Check links you touched are live. Dead-link fixes are a recurring PR category.

## Scripts and assets

`scripts/*.mjs` are **one-off, author-local utilities**, not a pipeline:

- Run with `node scripts/<name>.mjs` from the repo root. They depend on `sharp`, which is not
  declared anywhere (no `package.json`) — install it ad hoc if you need to run one.
- `process-readme-buttons.mjs` and `process-sponsor-badge.mjs` contain **hardcoded Windows paths**
  (`C:/Users/User/Downloads/...`). They will not run as-is. Edit paths locally; do not commit path
  changes as a "fix" unless asked.
- README imagery is committed as **WebP** (converted via `convert-readme-assets-webp.mjs`) with
  SVG for logos. Keep new README assets in the same formats and under `assets/`.

Sponsor rows in the README are hand-tuned HTML tables. A large share of commit history is sponsor
layout tweaking; treat that markup as intentional and fragile.

## Git conventions

Work happens on feature branches; `main` is the default. Commit style is mixed — both forms appear
and both are acceptable:

- Conventional Commits, scoped: `feat(skill):`, `docs(readme):`, `fix(stitch-skill):`,
  `skills(imagegen-frontend-web):`
- Plain sentence-case imperative: `Add IMG.LY sponsor`, `Increase featured sponsor size`

Prefer the scoped conventional form for skill content changes, since that is what the substantive
skill commits use. Push with `git push -u origin <branch>`. Do not open a PR unless asked.

## Gotchas

- Folder name ≠ install name. Check the frontmatter before telling anyone what to install.
- `taste-skill-v1` looks stale because it is. Leave it alone.
- `skills/taste-skill/blocks/` is documented but does not exist.
- No `package.json`, no CI, no tests — a missing build is not a bug to fix.
- The upstream project is `Leonxlnx/taste-skill`; README install commands point there. This
  checkout's `origin` may be a fork. Do not rewrite the README URLs to match a fork.
- Line count is a proxy for authority here: `taste-skill` (~1200 lines, 87KB) carries the
  project's real thinking. Read it before proposing design rules elsewhere.
