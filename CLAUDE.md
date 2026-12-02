# zekt-docs

Public, customer-facing documentation for Zekt (zekt.dev), published at
https://zekt-dev-org.github.io/zekt-docs/. Readers are customers (provider and consumer repository
owners) and people evaluating Zekt.

**This repository is public.** Everything committed here, including git history, is published.

## Layout

- Site source: `shaggy-series/` (Astro + Starlight). Pages are Markdown/MDX in
  `shaggy-series/src/content/docs/`, images in `shaggy-series/src/assets/`.
- The sidebar is hand-maintained in `shaggy-series/astro.config.mjs`. A page that is not listed
  there is unreachable: add every new page to the sidebar in the same change.
- Local preview: `cd shaggy-series && npm run dev`. Check that `npm run build` passes before
  opening a PR.
- `.github/workflows/deploy.yml` builds on every PR and deploys to GitHub Pages on push to `main`.
- `.docs-sync.json` records the last zektMainWeb production commit the docs were synced to.

## Keeping the docs in step with the product

The product lives in the private repository `zekt-dev-org/zektMainWeb` (local clone usually at
`C:\Develop\zektMainWeb`). Its `docs/releases.md` is the contract between the two repositories:
one entry per production promotion. **That file's header is the reference for the format, the
timing rule and the allow-list below; if they ever disagree, the header wins — flag the drift.**

Sync procedure ("sync docs to latest release"):

1. In zektMainWeb, fetch and read `docs/releases.md` **from `main`** (never from `prod`; entries are
   written on `main` before the promotion they describe).
2. An entry is live only if `git merge-base --is-ancestor <sha> origin/prod` succeeds. Entries
   that are not live are drafts: draft text may be prepared, but nothing from them is merged.
3. Process live entries newer than `last_synced_prod_sha` in `.docs-sync.json`, oldest first.
   Skip entries with `docs-impact: none`.
4. Update pages, sidebar and (where possible) screenshots, then set `last_synced_prod_sha` and
   `last_synced_date` to the newest processed entry.
5. Open a PR. Never push docs changes straight to `main`; a human merges.

### Where product facts come from

Owner rule (2026-10-14): information flows from zektMainWeb to the docs, never the other way. What
the product does is decided in zektMainWeb, from its code. These docs never originate a product
claim: not from their own existing pages, not from www.zekt.dev / `public/*.html` (those drift too),
and not by inference.

The only two inputs are:

1. live entries in zektMainWeb's `docs/releases.md`;
2. **fact briefs** sent by a zektMainWeb session, checked against the code. Facts tagged unverified
   in a brief are not published as fact.

**Zekt Gate pages** (owner decision, 2026-11-07) also take fact briefs sent by a zekt-gate session,
checked against Gate's code, and, once Gate keeps one, live entries in Gate's own release-entry
file, with the same "is it live" test. These sources apply to the Zekt Gate pages only; Core facts
still come only from zektMainWeb. Nothing is read from the zekt-gate repository directly: it all
arrives in a brief.

**Zekt Action facts** (owner decision, 2026-12-02) also come from fact briefs sent by a zekt-action
session, checked against zekt-action's code and tags. They cover the action itself: its inputs,
outputs, versions, logs and job summary, and how it fails. What Zekt does with a request the action
sends is Core behaviour and still comes only from zektMainWeb. A fact about a zekt-action version is
live only once that version is tagged and published; a claim about a moving tag (such as `@v3`) is
live only once that tag points at the version. Nothing is read from the zekt-action repository
directly: it all arrives in a brief.

Where a fact is missing, ask the zektMainWeb side (or the zekt-gate side, for Gate, or the
zekt-action side, for the action); don't infer it. Anything not yet backed by a release entry or a
brief is "awaiting brief" and must not ship as fact. Say so in the PR description.

### What may be read from zektMainWeb

The allow-list is enforced by these instructions, not by access control. Follow it exactly.

- **Allowed:** `docs/releases.md`, and a section of `docs/decisions/*.md` **only when a release
  entry or a brief cites it**, paraphrased, never copied.
- **Denied:** everything else, including `public/*.html`, `specs/**`, `docs/deferred/**`,
  `docs/billing/**`, `docs/validation/**`, `docs/incidents/**`, `docs/pending-checks.md`,
  `docs/staging-runbook.md`, `docs/stripe-live-cutover.md`, `ZEKT_PLATFORM_OVERVIEW.md`,
  `zekt-knowledge-base.md`, source code and configuration.

## Content rules

- **Never quote a price.** Link to https://www.zekt.dev/zekt-pricing.html instead. Prices copied
  into pages drift silently.
- **Never publish** Azure resource names, endpoints, environment names, settings, tokens or secrets,
  security/auth internals beyond what a customer needs to act, billing mechanics, or incident detail.
- Zekt Gate (zekt-gate.dev) is a separate product. Document it only in the **Zekt Gate** sidebar
  group (`shaggy-series/src/content/docs/gate/`); keep it out of the Core pages, and don't present
  Gate features as part of Zekt Core.

### Terminology

The public glossary (https://www.zekt.dev/zekt-terminology.html) may be linked for readers, but it
is not a source of facts: parts of it are known to be wrong.

- The customer is the Zekt **account**.
- A GitHub organisation is a **scope**, not an owner. Several Zekt accounts can each have
  repositories under the same organisation, and one account can hold repositories under several
  owners (organisations and personal accounts).
- Never write "the account's organisation" or "your organization's account". Use "organization"
  only for the GitHub concept.
- Use the product names as the public site does: Zekt Core, Zekt Shield, Zekt Chainlink, Zekt
  Analytics, Zekt Action, Directory/Registry, Provider, Consumer.

### Style

- Write for customers: what it does, how to use it, its limits. Lead with the task.
- Getting-started and how-to pages use Starlight components (`<Steps>`, `<Tabs>`, `<Aside>`,
  `<Card>`) in `.mdx` files.
- Screenshots are taken manually for now (no staging demo account yet). When the UI changes and a
  screenshot cannot be refreshed, say so in the PR description so it can be retaken.
