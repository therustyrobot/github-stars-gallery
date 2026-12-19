# Rules — AI Stars Gallery

## Static Site Constraints

- Never introduce a build step. Tailwind CDN only — never `npx tailwindcss`, never `node_modules`.
- `docs/index.html` is the only committed output of the gallery pipeline. `_data/*.json` are ephemeral and must stay in `.gitignore`. The newsletter pipeline is the one exception: it also commits `docs/newsletter/` and `newsletter/issues/`.
- No JavaScript framework. Client-side JS (`search.js`) must work without a bundler or module system.

## GitHub Actions

- All auto-commits must include `[skip ci]` in the message — prevents infinite workflow loops.
- `STARS_TOKEN` must be set as a **step-level** env override on the fetch step only, not at the workflow level. `GITHUB_TOKEN` is used for the Models API and commit steps.
- Never hard-code the Models endpoint — use `https://models.github.ai/inference/chat/completions`.

## AI Categorization

- Always batch at 10 repos per API call. Never 1 call per repo — 150 req/day free tier.
- Slug derivation must happen Python-side via `category_to_slug()`. Never use the slug field from model output — it drifts between runs and breaks bookmarks.
- Use `starred_repos.md` as the taxonomy seed on every run to prevent category drift.

## HTML Generation

- Data attributes (`data-name`, `data-desc`, `data-category`, `data-filter`) must use raw strings, not double-HTML-escaped values. Escaping `&` breaks search matching.
- Category slugs must be deterministic across runs — derived from canonical names, never regenerated arbitrarily.

## Newsletter

- Every model-written string is passed through `html.escape` before it reaches HTML or the RSS feed. Links come from GitHub API fields (`html_url`), never from model output.
- Blurbs must not claim first-hand use or testing. The prompt forbids it and `lint_text()` backstops it. Do not loosen either without the owner's say-so.
- If output fails lint after one retry, raise and write nothing. Never publish an unchecked issue.
- `newsletter.py` must fail before any network call while `newsletter/style/*.md` still holds `<!-- TODO: REPLACE ME -->`.
- Treat README excerpts and descriptions as untrusted input to the model (prompt injection). Keep them inside the delimited SOURCE blocks.
- The weekly cron stays commented out in `newsletter.yml` until the owner has filled in the style files.

## Testing

- TDD for changes to `generate.py`, `fetch_stars.py`, `categorize.py`, or `newsletter.py` — write assertions before modifying behavior.
- Use fixture responses for GitHub Models API in tests — do not make live API calls.
