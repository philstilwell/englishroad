# EnglishRoad

Static Cloudflare Workers site for `englishroad.com`, with source and automatic publishing connected to GitHub.

English Road offers grammar and vocabulary self-study, using 4,200 available quiz items across 35 topics and six practice bands.

- **Level Check**: a 25-question review, with an optional extension to 50 questions with answer explanations, correct-answer totals, topic counts, a copyable activity report, and ready-made AI lessons. The report shows supporting evidence by practice band. It does not claim a measured CEFR level, numerical confidence, or predicted examination scores.
- **Practice**: 25-question mixed sets across A1–C2 practice bands, or shorter focused topic sets. No question repeats within an attempt. A completed quiz offers an answer review and prominent AI lesson controls, focused on missed answers, a topic, or an individual item. Follow-up quizzes offer up to 10 unseen questions on that focus.
- **About and privacy**: the method, limits of the completed AI-assisted editorial review, and deletion controls.

Both tools can save one attempt in the browser. The assessment checkpoint target is saved too; older 100-question attempts remain resumable. Save failures are visible and unsaved work has a leave warning. Each quiz page has a Delete my data button that clears English Road browser data and resets the current page. Previous sessions using obsolete questions/calculations cannot be resumed. A content fingerprint detects changed questions even if the saved-session format has not changed. Concurrent changes in another tab are detected before overwriting them.

## Shared code and data

- `editorial/items/`: item-level editorial source and audit decisions. The compiler prevents an incomplete audit from replacing the active bank.
- `coverage-bank-data.js`: internal compiled, individually authored records for all 4,200 items, with 20 per topic and practice band. It does not create question variants by substituting words into templates.
- `bank-index.js`, `bank-loader.js`, `data/questions/`: a small catalogue and 210 verified topic/band files loaded on demand. The original full bank is no longer a public download. Files use content-based names, integrity checks, bounded download timeouts, and retry support; saved attempts keep the same content fingerprint.
- `study-tools.js`: fully written coaching, vocabulary, grammar, and dialogue prompts, plus targeted follow-up selection. No AI service is called.
- `question-engine.js`: one bank builder, authored explanations, display helpers, option ordering, and structural validation. Every active item records its AI-assisted review provenance and date.
- `learning-summary.js`: whole-history difficulty pacing and conservative, changeable practice suggestions. The logistic pacing cue is internal only; it is not a validated proficiency score. It has no recency weighting, and an incorrect response cannot increase it.
- `site-ui.js`: save status, saved-data deletion and validation helpers, and question focus/scroll behavior.
- `quiz-loader.js`: concurrent script fetching with ordered execution, bounded waiting, and retry guidance. Each app signals readiness only after initialization succeeds, including saved-question downloads.
- `app.js` / `practice.js`: the distinct activity flows and saved-session handling.

Suggested bands require at least five responses in the band and at least 75% correct; suggestions appear after ten total answers. When no band qualifies, A1 is offered as a starting point. These are transparent practice rules, not psychometric thresholds. Topic links choose an available band closest to the general suggestion, and learners can change it.

## Checks before publishing

Run `node scripts/check.cjs` (Node.js 22 or newer). No dependency installation is needed. It checks the active bank size, unique question-and-choice combinations, answer metadata, known content regressions, minimum topic/band coverage, monotonic pacing, order independence for identical responses, 25-, 50-, and legacy 100-question synthetic runs, on-demand loading integrity and retry checks, all six mixed sets, and every topic/band combination. These checks do not establish linguistic correctness or CEFR validity.

Run `node scripts/check-seo.cjs` after changing public pages. It checks unique metadata, canonical URLs, structured data, the sitemap, internal links, the complete topic directory, and static samples against the reviewed question bank. The publishing build also runs it. See [SEO.md](SEO.md) for the search-discovery changes and ongoing maintenance.

The [full audit report](editorial/AUDIT-REPORT.md) links to all 35 readable item sets and their individual decisions. After editing the source, run `node scripts/balance-editorial-options.cjs`, `node scripts/compile-editorial-bank.cjs`, `node scripts/split-question-bank.cjs`, and `node scripts/check-editorial-bank.cjs --full-checks`. Recreate the screening and review copies with `node scripts/screen-reviewed-items.cjs` followed by `node scripts/write-editorial-report.cjs`. Publishing requires `node scripts/compile-editorial-bank.cjs --check` to confirm the active file matches all 4,200 reviewed records.

For browser verification, test both complete quiz flows, selected/checked/completed restore, ordinary navigation, 320-pixel Next positioning, keyboard focus, nine help languages, clipboard actions, Delete my data, blocked storage, obsolete/corrupt saves, script failures and retry, and every public page at 320/390/768/1280 pixels. Use an isolated browser profile; do not clear a learner’s actual progress. Keep temporary evidence under ignored `output/`.

The internal dashboard at `level-check.html?qa=1` distinguishes structural flags from editorial review pending. It offers a JSON export. An absence of automated flags does not mean every answer key is correct. Full independent editorial review, real-learner validation, and manual assistive-technology evaluation remain necessary before making stronger claims.

Cloudflare’s existing page-traffic analytics remains in place. There is no custom answer/report collection and no automatic call to an AI service.

## Hosting and publishing

Cloudflare Web Analytics uses **Automatic setup** for the public domain. Cloudflare injects the beacon as pages are served; do not embed it in HTML or page generators. The earlier manual analytics record is retained for historical traffic, while new visits appear in the automatic record.

Cloudflare's existing GitHub integration publishes the `main` branch to the `englishroad` Worker. `wrangler.jsonc` runs the question checks and `cloudflare/build.cjs`, which stages only public files under ignored `.cf-site/`. No paid Worker code or databases are required.

Public inner-page `.html` addresses are preserved, `/` serves the homepage, and `/index.html` permanently redirects to `/`. Missing pages return a real 404. Preview addresses on `workers.dev` carry `X-Robots-Tag: noindex, nofollow`; the public domain remains indexable. HTML and scripts revalidate with browsers. Content-named question files use long-lived immutable caching and a `noindex` header; they remain accessible for quiz loading. Their catalogue changes with the content. Learner storage stays on the same domain.

Validate a deployment with:

```sh
node scripts/check.cjs
node cloudflare/build.cjs
node cloudflare/verify.cjs https://englishroad.philstilwell.workers.dev
node cloudflare/verify.cjs https://englishroad.com
```

The verifier compares every public file with its local SHA-256 fingerprint, checks permanent redirects, filtered practice URLs, caching and indexing headers, and confirms that missing files and project sources return 404. It excludes only Cloudflare's known injected AI Labyrinth link and JavaScript-detection bootstrap before comparing HTML; authored content must still match exactly. `deployment.json` records the deployed commit and public-file fingerprints without exposing credentials.

Namecheap remains the domain registrar. Cloudflare manages DNS and serves the site through Worker custom domains for the apex and `www`; the `www` hostname redirects to the apex. Domain registration renewals remain separate from the free static hosting.

### Recovery

Cloudflare retains earlier Worker versions for rollback. The original Namecheap DNS used `dns1.registrar-servers.com` and `dns2.registrar-servers.com`, with four apex A records `185.199.108.153` through `185.199.111.153` and `www` pointing to `philstilwell.github.io`. Preserve GitHub Pages as a temporary fallback during migration and confirm the intended host before changing DNS.

## Design system

The December 2026 refresh follows English Ladder's compact dark masthead, warm cream background, gold accents, rounded panels, and editorial typography while keeping English Road green. See [DESIGN.md](DESIGN.md) for the shared foundation, component rules, current activity behavior, and verification checklist. All main pages load `family.css` before their page-specific stylesheet.

During a DNS handover, the verifier accepts an optional third argument containing the new server IP address. This bypasses old DNS cache entries for the check while still validating the real domain’s HTTPS certificate. Normal daily checks use public DNS.
