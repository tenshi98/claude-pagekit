# Attribution

Every skill in `skills/` that came from somewhere else: where it came from, the licence it
carries, the commit it was taken from, and every change made to it here.

All four upstreams are MIT. Each vendored skill directory carries its upstream `LICENSE.txt`.

---

## Leonxlnx — taste-skill (5 skills)

- **Upstream:** https://github.com/Leonxlnx/taste-skill
- **Pinned commit:** `ccbc15639c97057cbfcf32ecebc38ef716e4bb37` (2026-08-24)
- **Licence:** MIT, Copyright (c) 2026 Leonxlnx

| Here | Upstream path | Frontmatter `name` | Changes |
|---|---|---|---|
| `design-taste-frontend` | `skills/taste-skill/` | `design-taste-frontend` | None |
| `minimalist-ui` | `skills/minimalist-skill/` | `minimalist-ui` | None |
| `high-end-visual-design` | `skills/soft-skill/` | `high-end-visual-design` | None |
| `industrial-brutalist-ui` | `skills/brutalist-skill/` | `industrial-brutalist-ui` | None |
| `full-output-enforcement` | `skills/output-skill/` | `full-output-enforcement` | None |

Directories are renamed to match each skill's frontmatter `name`. File contents are byte-identical
to upstream.

**Not bundled, deliberately:** `brandkit`, `imagegen-frontend-web`, `imagegen-frontend-mobile`
and `image-to-code-skill` (image generation and vision workflows — outside a no-account build),
`stitch-skill` (targets Google Stitch), `redesign-skill` (for existing codebases; PageKit starts
from empty), `gpt-tasteskill` and `taste-skill-v1` (variants of skills already bundled).

## AgriciDaniel — claude-seo (5 skills)

- **Upstream:** https://github.com/AgriciDaniel/claude-seo
- **Pinned commit:** `a1480c7e590b16001bd9dc1627eacdcd44d580f9` (2026-08-26)
- **Licence:** MIT, Copyright (c) 2026 agricidaniel

| Here | Upstream path | Changes |
|---|---|---|
| `seo-schema` | `skills/seo-schema/` | None |
| `seo-geo` | `skills/seo-geo/` | None |
| `seo-content` | `skills/seo-content/` | None |
| `seo-local` | `skills/seo-local/` | None |
| `seo-sitemap` | `skills/seo-sitemap/` | None |

Each of these ends with a `## DataForSEO Integration (Optional)` section. It is optional
upstream and PageKit never uses it — `CLAUDE.md` instructs the agent to skip anything requiring
an API key. The sections are left in place unmodified so the skills stay identical to upstream
and remain useful to anyone who does have DataForSEO.

**Not bundled:** the other 20 skills in that repo cover site-wide audits, e-commerce, backlinks,
hreflang, programmatic SEO, keyword clustering and image generation. PageKit builds one page for
a small business; those are out of scope, and several need Python or an API key.

## Corey Haines — marketingskills (2 skills)

- **Upstream:** https://github.com/coreyhaines31/marketingskills
- **Pinned commit:** `d4ff28a9c8d56c06809860bf2800d4f5224b52db` (2026-09-01)
- **Licence:** MIT

| Here | Upstream path | Changes |
|---|---|---|
| `copywriting` | `skills/copywriting/` | `evals/` removed. `SKILL.md` and `references/` unchanged |
| `cro` | `skills/cro/` | `evals/` removed. `SKILL.md` and `references/` unchanged |

`evals/` holds the upstream test suite, which has no function inside a bundled kit.

## Vercel — vercel-deploy (1 skill)

- **Licence:** MIT. Full text in `vercel-deploy/LICENSE.txt`
- **Obtained via:** https://github.com/Hainrixz/claude-webkit (MIT), commit
  `1bd88c31e1ce8d1a5f5e4d9b0ae264176bf2507e`, which vendored it unmodified
- **Changes:** None

Deploys to Vercel's sandbox endpoint and returns a preview URL plus a claim URL. No Vercel
account required, which is why it is the only deploy path PageKit offers by default.

---

## Original to this repo

MIT, Copyright (c) 2026 Jon Kraayenbrink. No upstream.

| Skill | What it is |
|---|---|
| `pagekit` | The seven-phase build flow, packaged so it works installed on its own in any project rather than only in a clone of this repo |
| `llms-txt` | Writes and validates `llms.txt` and `llms-full.txt` |
| `landing-es` | Spanish landing page copy conventions — address forms, CTA verbs, regional vocabulary, number and date formats, required legal pages, punctuation, and the English-to-Spanish traps that make a page read as machine output |

---

## Updating a vendored skill

```bash
UPSTREAM=Leonxlnx/taste-skill          # or AgriciDaniel/claude-seo, coreyhaines31/marketingskills
SHA=<new-commit-sha>
SCRATCH=$(mktemp -d)
git clone --depth 1 "https://github.com/$UPSTREAM.git" "$SCRATCH/up"
git -C "$SCRATCH/up" fetch --depth 1 origin "$SHA" && git -C "$SCRATCH/up" checkout "$SHA"
# copy the skill directories listed in the table above, then:
rm -rf "$SCRATCH"
```

Re-apply the local changes noted in the tables, bump the pinned SHA in this file, and re-run a
full end-to-end build before committing.
