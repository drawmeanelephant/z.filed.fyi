# Z.ai Field Guide

A bilingual (English + Chinese) static site about Z.ai and Zhipu AI: the company's
history, chat.z.ai, the GLM Coding Plan, and the GLM model line. Generated with
[la-famille](https://github.com/drawmeanelephant/la-famille/blob/v0.2.0/README.md),
a static site generator written in Go (the release pinned in `deploy.yml`).

## Build

With the la-famille binary available (set LA_FAMILLE to its path if needed):

```sh
la-famille --project-root . build                    # -> ./public/
la-famille --project-root . check                    # content validation
la-famille --project-root . rag --output "$PWD/rag-archive"
```

Or with make: `make build`, `make check`, `make rag`, `make publish`.

`make publish` runs two post-processing passes over the artifact: `scripts/strip-internal-nofollow.py` (internal links lose the sanitizer's `rel="nofollow"`; external links keep it) and `scripts/enhance-artifact.py` (hreflang alternates, graph theme injection, full-body search index, taxonomy cleanup, sitemap entry). The same script withholds two pieces of generator output the site does not publish: the `/unresolved-notes/` index, which under the no-stubs rule below can only ever be empty, and the "Linked from" backlinks panel that v0.2.0 injects after the footer, unstyled. Both are recorded in [docs/HOMESTEAD.md](docs/HOMESTEAD.md).

The RAG export lands in `rag-archive/`, outside `public/`: the generator also emits `rag-system.md` (repo workflows, README) and `rag-config.md` (a full file inventory), and only the content bundle belongs on the site. `make publish` copies just `rag-content.md` into `public/rag-archive/`, then runs `scripts/check-rag-coverage.py` to prove every `content/` source file made it into the corpus before `publish-check` closes the pipeline.

`public/` is the complete publish artifact. The site ships no external assets:
fonts and images are self-hosted.

Since la-famille v0.2.0 the generator also writes its build ledger into the
output root: `site-manifest.json` (every page's URL, title, frontmatter, link
graph and content hashes), plus `diff.json` and `diff.txt` (the change report
between two builds; a fresh CI build always reports a baseline). They describe
published pages only, so they ship as generated.

## Structure

- `content/` English edition (site root). `content/zh/` Chinese edition (`/zh/`).
- `templates/` the custom "zai" theme (layouts + partials). EN pages use
  `layout-zai.html` by default; ZH pages set `layout: "layout-zai-zh"`.
- `assets/` theme CSS/JS, self-hosted fonts, images.

## Deploy

`.github/workflows/deploy.yml` builds the site and publishes it to Cloudflare
Pages on every push to `main` (and on manual dispatch).

- Generator: pinned release `v0.2.0` of
  [drawmeanelephant/la-famille](https://github.com/drawmeanelephant/la-famille),
  downloaded and verified against the release `SHA256SUMS`.
- Pages project: `z-filed` → <https://z-filed.pages.dev/> (custom domain
  <https://z.filed.fyi/>).
- Required repository secrets: `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN`
  (set via `gh secret set`). The token needs Cloudflare Pages edit rights on the
  account. Values are never read by a local build.
- Each run runs `check` → `build` → `rag` (exported outside `public/`) → copy
  `rag-content.md` only → prune → `publish-check` → RAG coverage check →
  artifact audit (`scripts/audit-artifact.py`, portable and fail-closed), and
  fails if any of them fails. Nothing is uploaded unless the audit passes. That
  guard exists because a relative
  `--project-root` silently yields an empty RAG bundle (see B1 in
  [docs/HOMESTEAD.md](docs/HOMESTEAD.md)); the workflow keeps the project root
  at `.` and passes an absolute `--output`.
- Watch runs with `gh run list` / `gh run watch`.

## Content freshness

A static site cannot notice that a fact it hardcoded has gone stale.
`.github/workflows/freshness.yml` re-asserts those facts weekly against their
live sources and opens (or updates) a single `freshness`-labelled issue when
they drift, closing it again once they are back in range.

What it checks, against `scripts/claims.json`:

| Group | Source | Covers |
|---|---|---|
| `github` | GitHub API | 19 repositories' star counts (`zai-org`, `THUDM`) |
| `repos` | GitHub API | license and creation date for the two repos the site states structurally |
| `changelogs` | zcode.z.ai, autoclaw.z.ai | newest published version vs the version cited |
| `model_releases` | docs.z.ai release notes | release dates for GLM-5.3 and GLM-5.3-Flash |

Run it by hand:

```sh
python3 scripts/check-freshness.py           # human-readable
python3 scripts/check-freshness.py --json    # machine-readable
python3 scripts/check-freshness.py --only github
```

Exits non-zero on drift **or** on a fetch failure, so a check that cannot reach
the network never reports success. Set `GITHUB_TOKEN` to use the authenticated
API budget (5000/hr instead of 60/hr); the run walks ~21 repositories.

**Tolerances are deliberate.** Star counts move daily, so each entry carries a
`star_tolerance_k`. Routine drift stays silent; a repo that is renamed, deleted,
relicensed, or jumps a major version still trips the check. When you do update a
figure, update both `scripts/claims.json` and the page it names.

## Notes

- This is an independent project. Not affiliated with Zhipu AI or Z.ai.
- Licensing placeholders: TBD by the repository owner.
