# Facebook Page Post Writer

Drafts Facebook Page posts for Malaysian SMEs with scannable copy, one clear CTA, hashtags, and a visual direction.

## What it does

Facebook Pages are still where many Malaysian SMEs reach customers: a shop, clinic, service
business, or F&B outlet. Posts often become a wall of text with no ask, or a Threads-style one-liner
that wastes the space. This skill writes **new** Page posts for Malaysian SMEs using Facebook's
mechanics: scannable text, an optional link preview, one clear CTA, moderate hashtags, and a visual
direction.

## When to use

**Use when:**
- A Page post is needed for a Malaysian SME.
- A promotion, opening, product, or tip must become a Page post.
- A draft must be rewritten for Facebook mechanics.
- A post needs a clear CTA and a visual direction.

**Do not use when:**
- Writing a Threads post, which has different mechanics. Use `threads-post-writer`.
- Adapting existing approved copy into BM or English. Use `bm-content-localiser`.
- Building the customer evidence story. Use `case-study-builder`.
- Writing a full landing page. Use `landing-page-copy`.

Trigger phrases: "write a Facebook post", "buat post Facebook Page", "rewrite for our Page", "promo
post for FB".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/facebook-page-post-writer` | `.claude/skills/facebook-page-post-writer` |
| OpenAI Codex | `~/.agents/skills/facebook-page-post-writer` | `.agents/skills/facebook-page-post-writer` |
| OpenCode | `~/.config/opencode/skills/facebook-page-post-writer` | `.opencode/skills/facebook-page-post-writer` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/facebook-page-post-writer.git ~/.claude/skills/facebook-page-post-writer
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/facebook-page-post-writer.git ~/.agents/skills/facebook-page-post-writer
```

Older Codex builds read `~/.codex/skills/facebook-page-post-writer` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/facebook-page-post-writer.git ~/.config/opencode/skills/facebook-page-post-writer
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

```
## Primary Text        [scannable body]
## Headline            [optional]
## CTA                 [one clear ask]
## Hashtags            [a few, relevant]
## Visual Direction    [image or carousel]
## Link / First Comment[if needed]
## Character Count
## Claim Check         [facts and approval]
## Needs confirmation  [unconfirmed details removed from the post]
```

Worked example (fictional): **Kedai Kopi Hana**, a fictional Malaysian coffee shop opening a second
outlet in Subang Jaya.

```
## Primary Text
Outlet kedua kami dah buka di Subang Jaya.

Menu sama, kopi sama, cuma lebih dekat. Datang awal untuk sarapan, tempat penuh lepas pukul 9.

Nak lokasi dan waktu buka? Komen "LOKASI" dan kami hantar.

## CTA
Comment "LOKASI"

## Hashtags
#KedaiKopiHana #SubangJaya #KopiMalaysia

## Visual Direction
Photo of the new outlet front, sign visible.

## Claim Check
Opening and location approved by owner; no prices or statistics used.
```

Illustrative copy for a fictional business, not a real result.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 96.6) on 2026-12-06.

## Regional notes

Malaysia-first. Use natural business BM, not textbook; `adalah`, `ialah`, `oleh itu`, `namun` and
`sekiranya` give way to plain phrasing. Facebook allows longer copy, links, and moderate hashtags, so
this skill does not inherit the Threads rules. Do not invent numbers, present demo content as real,
or use a fake testimonial; quotes must be real and permitted. Prices and deadlines must be approved
before posting. PDPA applies; redact personal data, and do not use a customer's photo or name
without permission. This is not legal or advertising-compliance advice.

**Portability notes (SEA):** Facebook reach, language, and Page features vary by country. Keep the
mechanics; re-check local norms.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
