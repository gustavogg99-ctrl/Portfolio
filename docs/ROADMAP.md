# Roadmap

What's done, what's next, and what is waiting on Gustavo. **Read this first when starting a new session**, after `AGENTS.md` and `docs/SOURCES.md`.

Update this file in the same PR whenever an item changes status.

_Last updated: 2026-12-02 (Part 52: Next.js 16.4.6, ADR-057; next is the handoff). Earlier, 2026-12-02 (Part 51: re-evaluation of Setubal's portfolio done, ADR-056; next is PORTFOLIO-44, then handoff). Earlier, 2026-12-02 (handoff after Part 50: next chat starts with the re-evaluation of Gustavo Setubal's updated portfolio, Notion `PORTFOLIO-45`). Earlier, 2026-12-02 (Part 50: title leaves "AI Builder", ADR-055). Earlier, 2026-12-02 (Part 49: resume PDFs with "Dec 2026 – Present", no pending resume swap). Earlier, 2026-12-02 (Part 48: Aoop role current, "Starting" label dropped, ADR-054). Earlier, 2026-11-26 (Part 47: resume PDFs without SQL and with "prototype" for the Support Agent). Earlier, 2026-11-26 (Part 46: SQL out of skills, blog English link fixed). Earlier, 2026-11-25 (Part 45: resume PDFs with the approved MerkurIA line. Earlier, Part 44: MerkurIA reduced to the approved line, ADR-052; Part 43: resume PDFs with the exact title). Gustavo's source file now has the exact Aoop title and the MerkurIA line, so later exports keep them._

## How we work

- One part = one branch + one pull request + entries in `docs/CHANGELOG.md` (and an ADR in `docs/DECISIONS.md` for any non-trivial decision) + the matching task updated in Notion.
- Before opening a PR: `npm run check`, `npm run build`, and a Playwright pass (desktop 1440×900, mobile 390×844, dark and light). Send screenshots.
- Gustavo reviews and merges with **"Create a merge commit"**, then deletes the branch. Never merge without his go-ahead. **Every time a PR is opened, send him the PR link** (where the merge button is), together with the preview link.
- When information from Gustavo is needed, ask for **one item at a time**.
- If a claim isn't backed by `docs/SOURCES.md`, don't publish it.
- **Chat rotation:** Gustavo starts a new chat every **3 parts** (always right after a merge). See "Handoff" below.
- **Previews:** every PR has a Vercel preview behind Vercel Authentication. Gustavo opens it logged in before merging; when a change touches the contact form, he sends one real message from the preview (automated tests mock Formspree).
- **Blog in the Writing section** is automatic (RSS, ADR-020). A post whose title trips the claims guard is shown only after Gustavo reviews it (`blog.allowed`).
- **Content review:** done; Gustavo reviewed and approved the site text on 09/11/2026.
- **Decisions worth a blog post** are written up in the Notion task with the reasoning (e.g. the CSP trade-off in `PORTFOLIO-07`), for the future post about building this site.
- Notion: project "Portfólio pessoal (site)" (code `PORTFOLIO`) in "GG — Central de Projetos", tasks `PORTFOLIO-01` to `PORTFOLIO-29` (09 = ServiceNow, closed in Part 12; 11–13 = Parts 9–11; 14 = Part 12; 15 = Part 13, which also holds the private list of banned terms; 16 = Part 14; 17 = Part 15; 18 = Part 16; 19 = Part 17; 20 = Part 18; 21 = Part 19; 22 = Part 20, which also records Part 21; 23 = Part 22; 24 = Part 23; 25 = Part 24; 26 = Parts 25 and 26; 27 = Part 27; 28 = Part 28; 29 = Part 29; 30 = Part 30; 31 = Part 31; 32 = Part 32; 33 = Part 33; 34 = Part 34; 35 = Part 35; 36 = Part 36; 39 = Part 40, tool logos; 42 = Parts 43 and 45; 43 = Parts 46 and 47; 38 = Part 48; 44 = Part 52, Next.js security update; 45 = Part 51, the re-evaluation of Gustavo Setubal's updated portfolio). New tasks get the next free code (the next one is `PORTFOLIO-46`). Codes are not in part order: check the Tarefas base before creating one.
- **Session setup for GitHub (learned in Parts 20 to 22):** at the start of a chat, call the repository tool `add_repo` for `gustavogg99-ctrl/Portfolio` with push access, or the git proxy refuses `git push` (403, "not in this session's authorized repository set"). `gh pr create` fails (GraphQL is blocked): open PRs with `gh api repos/gustavogg99-ctrl/Portfolio/pulls --method POST --input <json>`. A PR's CI can start a few minutes late; wait for the `check` run, never push an empty commit. Re-checked in Part 23: `gh auth status` reports an invalid `GH_TOKEN`, but `gh api` still works through the proxy (open the PR and read check runs with it); `npm ci` is needed before `npm run check`; Python Playwright with Chromium is available in the sandbox (serve `npx next start -p 3000` after `npm run build`, kill it afterwards).
- **Other repository:** the Autoria em Forma service page lives in `gustavogg99-ctrl/autoria-em-forma-pipeline` (private; `pagina/fonte.html` → `python3 -I pagina/gerar_site.py` → `site/`). Changes go through a branch + PR there too; merging to `main` deploys to Cloudflare. Branch preview builds fail on that project (production builds pass).
- **"Now" must stay current** (ADR-031): change `updated` on every edit; the work line changes the day Gustavo is hired; the study line and the "In progress" certifications change together; the project line never claims more than the Support Agent repository proves.
- **Writing rules added on 2026-11-09:** no em dashes in visible text (test enforces it); page titles use `|`; the claims guard also scans the dictionaries; the privacy page must change when a provider or a collected field changes (ADR-027).
- **Other repositories touched in Parts 12–14:** `support-agent-governance-prototype` (branch + PR; its own CI runs `python -m unittest discover -s tests` on Python 3.10 and 3.13; a card claim about it changes only after its PR is merged) and the profile repository `gustavogg99-ctrl/gustavogg99-ctrl` (profile README; edited directly on `main` with Gustavo's explicit OK).
- **GitHub account and repository settings** (name, bio, pins, repo description/website, contribution settings) change only with Gustavo's explicit OK for each change, through his Chrome: the API proxy refuses repository-settings writes. It also refuses deleting branches (API and `git push --delete`): Gustavo deletes them on the Branches page, or via his Chrome.
- **Banned terms** live only as hashes in `src/content/claims.ts` (ADR-030). The plain list is in the private Notion task `PORTFOLIO-15`; add one with `npm run claims:hash -- "term"`. Never write a banned term in plain text in this public repository.
- **Performance without Gustavo's Chrome (Parts 30 to 32):** install `lighthouse@12` in a separate folder, point `CHROME_PATH` to Playwright's Chromium, and run 3 times per form factor against `npx next start -p 3000` (median). For a "before" number, build `origin/main` in a `git worktree` with its own `npm ci` (a symlinked `node_modules` breaks the Turbopack build). Local numbers are only comparable with each other, never with PageSpeed.
- **Local checks:** before serving a build for Playwright, make sure no old `next-server` is still on port 3000 (`pkill -f next-server`), or the check reads a stale build (happened in Part 13; re-verified in Part 14).
- Vercel: project `portfolio`, production domain `gustavorodrigues.vercel.app`; every PR gets a preview URL (open it logged in to Vercel). Check it before merging. **Long branch names are shortened in the preview URL** (e.g. `portfolio-git-part-33-resume-d1ebcf-…`): take the link from the Vercel bot comment on the PR (`gh api repos/gustavogg99-ctrl/Portfolio/issues/<n>/comments`), never build it from the branch name (learned in Part 33).
- **Resume source file (Part 33):** Gustavo's LibreOffice source now carries the "with prompt v2 and the guardrail" wording and "102 tests". Every new export is still compared line by line with the PDFs in `public/resume/` before it replaces them: the first export of 16/11 had lost both and was rejected.
- **Google Search Console (Part 35, ADR-046):** URL-prefix property `https://gustavorodrigues.vercel.app/`, verified by `public/google4f8e9eef3fd71ea9.html` (must stay); `sitemap.xml` submitted 16/11/2026, "Processed", 8 pages. Clicks that confirm something in Gustavo's Google account may be blocked for Claude by the session's permission check: then give him the exact steps.

## Handoff (every 3 parts)

Count the parts finished in the current chat. When the **3rd** one is merged (or earlier if Gustavo asks, or if the chat shows signs of losing context: re-asking answered questions, contradicting a decision, skipping a rule):

1. Tell Gustavo it's time to switch, before starting the next part.
2. Open a small docs PR updating this file: move finished parts to "Done", refresh "Next" and items waiting on him, update "Last updated", and record any new agreement made in chat.
3. After he merges it, give him the ready-to-paste prompt for the new chat (the standard one at the end of this file).
4. Don't start new work in the old chat after that.

## Done

| Part | What | PR |
|---|---|---|
| 1 | Foundation: Next.js 16, i18n `/en` `/pt`, validated content, CI, docs | #1 |
| 2 | Visual skeleton: profile card, sticky nav, theme, language switch | #2 |
| 3 | Hero (typewriter), About, Skills | #3 |
| 4 | Projects section + Autoria em Forma case study (diagram, sanitized code) | #4 |
| — | Vercel connected: PR previews, all deployments behind Vercel Authentication (ADR-019) | — |
| 5 | Experience, Education & courses, Certifications, Now | #6 |
| 6 | Writing (blog RSS, newest 3 per language) and Contact (Formspree) | #7 |
| 7 | Security headers (CSP per ADR-022), hreflang, Open Graph, sitemap, robots, accessibility fixes | #8 |
| — | Pre-launch: "Now" sub-section hidden (ADR-023) | #10 |
| — | Pre-launch: Observatory grade no longer shown; hero with two counters (ADR-024) | #11 |
| 8 | Published on **gustavorodrigues.vercel.app**: Web Analytics, Standard Protection (ADR-025) | #12 |
| — | Live measurements (docs only): Observatory B+ 80/100, PageSpeed 100×4 mobile and desktop, axe 0 (2026-11-08) | #14 |
| 9 | Post-launch technical fixes: localized 404, Person JSON-LD, own icons, 320 px header, heading order (ADR-026); old domain → 308 | #14 |
| 10 | Content review: hero/tagline/meta, privacy page (LGPD), no em dashes, Autoria numbers after its 2nd job (ADR-027); Autoria service page "paused" (other repo, PR #1) | #15 |
| 11 | Compact profile card below 1024 px, hero on a phone's first screen (ADR-028) | #16 |
| 12 | Shark in ServiceNow bootcamp under Education & courses, not a certification (ADR-029) | #18 |
| — | Docs only: Autoria em Forma "14 real errors → rules" and "111-item checklist in 12 stages" confirmed by Gustavo after the 2nd job; site unchanged | #19 |
| 13 | Public repository hygiene: banned terms stored as hashes, neutral SOURCES.md, README path fix (ADR-030) | #20 |
| 14 | Support Agent card: 20 automated tests in CI (other repo, PR #1); "No automated tests yet" removed | #21 |
| 15 | "Now" back under About: work (available now), study (SC-900, Scrum Master), project (Support Agent v2) (ADR-031) | #23 |
| — | Outside this repo: GitHub photo = site photo (Gustavo); `ethical-ai-policy` README names the related project correctly (that repo, PR #1); stale branches deleted by Gustavo (the proxy refuses branch deletion) | — |
| 16 | Autoria em Forma card leads with the 2 delivered jobs; "paused" only in the badge and one line | #24 |
| 17 | MerkurIA: "No formal title in a small team" replaced by "Led project management and the security and governance of client projects" (same facts) | #25 |
| 18 | Resume PDFs EN/PT without the phone number; freelance entry in Experience (ADR-032) | #27 |
| 19 | Autoria blocking/triage checks described as the code runs them (ADR-033); tools confirmed by Gustavo in Experience, Skills and the resume | #28 |
| 20 | Autoria em Forma: excerpt of the Claude project's instructions (original + translation + fidelity note), not a "prompt" (ADR-034); part B of `IFOOD-01` only | #30 |
| 21 | Wording fix in the Part 20 excerpt: "makes the check fail", no "blocks the delivery" (ADR-033); Gustavo's choice | #31 |
| 22 | Autoria em Forma: numbers of the 2 real jobs on the card and the case page (versions until client acceptance, tracked changes per revision, comments), anonymous, "accepted by the client" (ADR-035); part A of `IFOOD-01` | #32 |
| 23 | Support Agent card and "Now" line after the v2 short version (repository PRs #2 to #7): evaluation numbers, guardrails, the README's limitations and an "Evaluation results" link (ADR-036); `IFOOD-03` | #34 |
| 24 | Autoria em Forma case page: timed test by hand × pipeline, n=1, fictional document, with limitations and what went wrong in each condition (ADR-037); `IFOOD-05` | #36 |
| 25 | Wording of the "processing time not measured" limitation, now that the timed test exists (no new claim) | #37 |
| 26 | Timed test: one note on what was found after the run (page numbers of the by-hand file, reference order, Word/Docs pagination); numbers untouched (ADR-038) | #38 |
| 27 | Autoria em Forma: regression suite count updated from 29 to 41 (ADR-039) | #39 |
| 28 | Resume PDFs (EN/PT) replaced by the 10/11/2026 site versions, no phone number: Autoria numbers and 41 tests, Support Agent v2 numbers, new skill line (ADR-040) | #40 |
| 29 | Skills section aligned with the resume ("LLM evaluation (accuracy and cost)", "Claude (API and connectors)"); resume line says the "0 of 21" is with prompt v2 (ADR-041). Closes the site side of the iFood intensive | #41 |
| 30 | Projects right after the hero; named shortcut to the Autoria case; "Read the case study" on any card with a page; back link to the card (ADR-042) | #43 |
| 31 | Support Agent case page (EN/PT, 7-step diagram from its public repository); share image per case; details only on cards without a page; results link fixed to `#results` (ADR-043) | #44 |
| 32 | Quick read (problem, my role, evidence) and preview on both case studies: recorded EVAL-011 result for the Support Agent, illustrative before/after for Autoria; Support Agent test count 102 (ADR-044) | #45 |
| 33 | Resume PDFs (EN/PT) replaced by Gustavo's 16/11/2026 export: Support Agent line says 102 tests; "prompt v2" wording now in his source file | #47 |
| 34 | Autoria case: deliveries job headings h3 under the h2 (live PageSpeed had Accessibility 99, `heading-order`); live PageSpeed of home and both cases in the CHANGELOG; mobile header stays icon-only (ADR-045) | #48 |
| 35 | Google Search Console: verification file for the URL-prefix property (ADR-046); sitemap submitted after the merge | #49 |
| 36 | Docs only: Observatory re-measured on the live site after Parts 30 to 35, B+ 80/100, 11/12, only `'unsafe-inline'` (unchanged) | #51 |
| 37 | Hired by Aoop (NTT DATA): employer rule withdrawn, Experience entry "Starting Dec 2026", "Now", ServiceNow skills, resume PDFs replaced (ADR-047) | #52 |
| 38 | Support Agent card, case page, preview and "Now" republished with the 24/11/2026 run: masking, injection detection, held-out set, 149 tests (ADR-048) | #53 |
| 39 | Autoria em Forma: card links the public pipeline repository; "private" wording removed from the card, code note and timed test (ADR-049, `GHREADME-07`) | #54 |
| 40 | Tool logos next to the skills that are tools, original colors on a light tile; 17 files in `public/icons/` with credits (ADR-050, Notion `PORTFOLIO-39`) | #55 |
| 41 | Resume PDFs (EN/PT) from Gustavo's 25/11/2026 export: Support Agent line says "rules alone: 14/30" and 149 tests; Aoop still "Starting Dec 2026" | #56 |
| 42 | Aoop role with the exact contract title "ServiceNow Technical Consultant - JR" in Experience and "Now"; "AI track" removed (ADR-051) | #57 |
| 43 | Resume PDFs (EN/PT) with the exact contract title and the AI work as planned (no phone number) | #58 |
| 44 | MerkurIA reduced to the one line approved in the "Rumo à Microsoft" plan; three unprovable claims removed (ADR-052, Notion `MSFT-01`) | #59 |
| 45 | Resume PDFs (EN/PT) from Gustavo's 25/11/2026 export with the approved MerkurIA line; Aoop title now in his source file (Notion `PORTFOLIO-42`) | #60 |
| 46 | SQL out of the skills list; blog English link `/category/en/` (ADR-053, Notion `PORTFOLIO-43`) | #61 |
| 47 | Resume PDFs (EN/PT) from Gustavo's 26/11/2026 export: no SQL, Support Agent labelled prototype | #62 |
| 48 | Aoop role current (first day 02/12/2026): `upcoming` removed, "Now" line says he works there (ADR-054, Notion `PORTFOLIO-38`) | #63 |
| 49 | Resume PDFs (EN/PT) from Gustavo's 02/12/2026 export: Aoop period "Dec 2026 – Present" (file swap, ADR-032) | #64 |
| 50 | Hero title and meta description leave "AI Builder" and follow the resume header (ADR-055, Notion `LINKEDIN-24`) | #65 |
| 51 | Re-evaluation of Setubal's updated portfolio: "Next case study" link on case pages, trademark line in the footer, the rest rejected (ADR-056, Notion `PORTFOLIO-45`) | #67 |
| 52 | Next.js 16.4.6 and `npm audit fix`: local build no longer stops on the security check, 0 vulnerabilities (ADR-057, Notion `PORTFOLIO-44`) | #68 |

## Next (in order)

The site is **live and shared** (link in the resume, LinkedIn and GitHub). Everything up to Part 50 is merged. **A new chat starts at 0 after this handoff (02/12/2026, after Part 50).** It starts with item 0 below, not by asking what to do next.

Context the new chat needs (02/12/2026):
- Gustavo started at **Aoop (NTT DATA) on 02/12/2026** as "ServiceNow Technical Consultant - JR" (ADR-051, ADR-054). Never call the role an "AI track".
- **iFood rejected the application on 30/11/2026.** The site no longer positions him as "AI Builder": hero title "ServiceNow · Applied AI · AI Governance" / "ServiceNow · IA aplicada · Governança de IA" (ADR-055). The long-term track (AI Builder, Microsoft/Purview or hybrid) is still open in Notion (`CARREIRA-IA-03`); don't decide it on the site.
- MerkurIA stays one line (ADR-052). SQL stays out of skills (ADR-053). Support Agent is a prototype with synthetic tickets.
- Gustavo's standing rule for every chat: **Claude does everything it can by itself**, hands Gustavo only what it really cannot do, and asks for his decision only on important things. Always send the PR merge link.

### 0. First task of the new chat: re-evaluate Gustavo Setubal's updated portfolio (Notion `PORTFOLIO-45`)

On 16/11/2026 Gustavo compared this site with Gustavo Setubal's public portfolio (document "Melhorias para o portfólio de Gustavo Rodrigues"); that led to Parts 30 to 34 (ADR-042 to ADR-045, improvement 4 rejected). Setubal has since **updated his portfolio**. Gustavo will paste the link in the new chat. The question is: **does anything on this site need to change because of it, yes or no?**

Rules for this task:
1. **Be 100% honest.** "Nothing to change" is a valid and welcome result; so is "a lot to change". Don't invent work to justify the analysis, and don't hide real gaps.
2. Read the whole site Gustavo sends (the shell can't reach `*.vercel.app` and many hosts: use WebFetch, or Gustavo's Chrome when a page needs rendering). Look at both languages if it has them, desktop and mobile.
3. Read this site as it is now (`src/content/`, the live site in Gustavo's Chrome if needed) and what was already decided: section 1 below, ADR-042 to ADR-045, ADR-055.
4. List only what is **new or different** in Setubal's site since 16/11 (and anything the first analysis missed), and classify each item: **already on this site**; **fits** (which file changes and which SOURCES.md fact backs it); **needs a new fact from Gustavo** (say exactly which); **conflicts with a rule or decision** (name it: ADR-001 never copy text, images, logos or layouts, only ideas; no unverifiable numbers; no skill bars; claims guard; no em dashes; colors only via tokens; ADR-045; ADR-055).
5. Give Gustavo one short verdict first (change or don't, and why), then the list. Ask for decisions one item at a time and only on what matters; group small related items into one part. Any change = one part (branch + PR + CHANGELOG + ADR if non-trivial), preview checked before merging, because the site is public.
6. Record the outcome in Notion `PORTFOLIO-45` (verdict, items, what was done or rejected and why) and close it.

~~After item 0: `PORTFOLIO-44`~~: done in Part 52 (Next.js 16.4.6, ADR-057).

Agreed on 09/11/2026 (this chat): **hero counters stay for now** (may be revisited later); **site text reviewed and approved by Gustavo** (the deferred content review is done); **`gustavorodrigues.vercel.app` is the final domain** (no custom domain).

### 1. What was left from Gustavo's first analysis of another portfolio (Gustavo Setubal's, 16/11/2026): done (Parts 30 to 34)

Parts 30 to 32 (ADR-042 to ADR-044) delivered improvements 1 to 3; Parts 33 and 34 closed what was left:
1. ~~Resume PDFs with "102 tests"~~: **done in Part 33** (16/11/2026).
2. ~~Improvement 4, visible labels in the mobile header~~: **not done**, decided in Part 34 (ADR-045): the header stays icon-only.
3. ~~Live PageSpeed~~: **done in Part 34** (16/11/2026, numbers in the CHANGELOG). It found the heading-order issue on the Autoria case, fixed in the same part.

How item 1 was handled (kept for the record):

Gustavo analysed another portfolio and wrote a document with what he would like to add to this one. He brings it to the new chat. How to handle it:

1. Read the whole document before proposing anything. Ask for it if it was not attached.
2. Classify each idea against this site and these docs: **already on the site**; **fits** (say which file changes and which SOURCES.md fact backs it); **needs a new fact from Gustavo** (say exactly which); **conflicts with a rule or decision** (name the ADR or rule, e.g. ADR-001 on what not to copy from a reference site, no unverifiable numbers, no percentage bars or skill levels, the claims guard, no em dashes, colors only via tokens).
3. Present the classification as one short list, then ask Gustavo one item at a time which to do and in what order. Group small related items into one part; anything non-trivial gets an ADR.
4. Never copy text, images, logos, layouts or other distinctive elements from the other portfolio: take the idea, write it for this site. Content still comes only from `src/content/` backed by SOURCES.md.
5. The link is shared from the iFood application (16/11/2026), so every change is public as soon as it merges: check each preview before merging, as usual.

**Received and classified on 16/11/2026** (document "Melhorias para o portfólio de Gustavo Rodrigues"; reference: another public portfolio). Plan agreed with Gustavo, 3 parts in this chat:
- **Part 30 (done, ADR-042):** improvement 1 (projects right after the hero, named shortcut to the featured case) + the base of improvement 2 that serves both cases (case link on any card with a page, card anchors, back link to the card).
- **Part 31 (done, ADR-043):** improvement 2, Support Agent case page in EN/PT + a share image per case. No code excerpts.
- **Part 32 (done, ADR-044):** improvement 3, quick read and preview on both cases, with the role lines Gustavo approved; Support Agent test count 102 on the site. Resume PDFs with "102 tests": done in Part 33.
- **Improvement 4 (visible labels in the mobile header):** judged in Part 34; not done (ADR-045).
- Performance: compare Lighthouse before and after any added media, same conditions (Part 30 baseline is in the CHANGELOG; the live site is measured with Gustavo's Chrome when it is connected).

### 2. iFood intensive (until 16/11/2026, 23:59): site side closed on 10/11/2026

**Status (Gustavo, 10/11/2026):** with Parts 28 and 29 the site work for the intensive is finished. No further site part is planned before the application. Until Gustavo submits on 16/11, the site changes only if he asks. What remains of the intensive is not site work and is tracked in the Notion project `IFOOD` by the manager chat: sending the application (`IFOOD-04`) and the optional n8n newsletter automation (`IFOOD-06`, not started).

Gustavo applies to the iFood GenAI internship (AI Builder track) on **16/11/2026** (deadline 17/11) and puts this site's link in the form, so the site is shared from then on. Until 16/11 the site only changes for the items below. Plan, schedule and rules: Notion project `IFOOD` ("Candidatura iFood GenAI — AI Builder"), tasks `IFOOD-00` to `IFOOD-06`. A separate "manager" chat coordinates; this repository's chat only does the site parts.

- **`IFOOD-01` is complete (Parts 20 to 22, 10/11):** the excerpt of the instructions of the Claude project that runs the Autoria pipeline (ADR-034) and the numbers of the 2 real jobs on the card and the case page (ADR-035). Rules that stay: the excerpt is labelled as **project instructions**, never "prompt sent to a model" or "API prompt" (the pipeline calls no model by API), and its rules **evolved after the 1st job**, so never say they applied then; the numbers are **"accepted by the client"**, never "approved" (approval by the university only happens at the end of Nov/2026, and any line about it needs Gustavo's confirmation); **check results, triage items and comment prefixes are deliberately not published** (SOURCES.md). The section heading stays "Code excerpts" (ADR-034).
- **`IFOOD-03` is complete (Part 23, 10/11):** Support Agent card and "Now" project line updated with what the `support-agent-governance-prototype` repository proves after its v2 short version (`IFOOD-02`, merged 10/11 in its PRs #2 to #7). Rules that stay: always shown with the README's limitations; numbers change only with a new `results/eval_results.json`; never "works in production" or "the larger model is needed" (ADR-036).
- **`IFOOD-05` (optional, done in Part 24, 10/11; merged, with follow-ups in Parts 25 to 27):** timed test of the Autoria pipeline, by hand × pipeline, on one fictional document, run by Gustavo on 10/11/2026 (protocol written before measuring, in the Notion task). Published as a block on the **case page only** (ADR-037): both times side by side (4 h 56 min 45 s net by hand; 18 min 20 s on the clock and 3 min 45 s active with the pipeline), the checks and checklist counts of both outputs, what went wrong in each condition, the method and 8 limitations. Rules that stay: "controlled test, n=1, fictional document"; never "hours saved", "faster" or a ratio; never extrapolated to the 2 real jobs (no baseline); no institution, course or client named; real-job numbers and test numbers stay in separate blocks. Record: `claude/Resultado_IFOOD05_Teste_Cronometrado.md` in the Autoria Claude project.
- The form question "What appears in your AI portfolio?" is answered only with what is on the site at submission (rule in the Notion project).

### 3. Before sharing the link (pre-sharing review, 09/11/2026)
Ask Gustavo one item at a time; sharing is his call (ADR-025).
- Done on 09/11/2026 (outside this repo, with Gustavo's approval): GitHub name "Gustavo Rodrigues", bio "AI Builder · AI Governance", profile URL, Portfolio repo pinned with description and the new site, profile README links the portfolio and uses the official certification names, private contributions shown. Writing section checked live: 3 posts.
- Sharing: the link goes into the iFood application on 16/11 (item 2).
- Replacing the resume: Gustavo exports the `_site` versions (no phone) himself; compare their text with the previous PDFs and publish only facts he confirmed. **Done again in Part 28 (10/11/2026).** Part 29 settled the two open points: the skill is on the site and the "0 of 21" line says prompt v2 (ADR-041). If Gustavo exports the resume again from his source file, that export must carry the same wording (Support Agent line, EN and PT).
- Done on 09/11/2026: availability and "Now" (Part 15), GitHub photo, `ethical-ai-policy` README, stale branches, Autoria card order (Part 16), MerkurIA wording (Part 17), resume (Part 18), hero counters (kept for now), resume line about the Autoria checks (Part 19).

### 4. Optional
- ~~Submit `sitemap.xml` to Google Search Console~~: Part 35 (ADR-046); the verification file in `public/` must stay.
- Re-measure Observatory/PageSpeed after big changes (docs only, ADR-024). The shell can't reach `*.vercel.app`; use Gustavo's Chrome (PageSpeed on 16/11/2026, Parts 34 and 35; Observatory on 16/11/2026, Part 36: B+ 80/100, unchanged).
- Search Console: after a few days, look at "Pages" (indexing) and "Performance" with Gustavo; docs only.

## Later

- **Mid-March 2027, official rename Aoop to NTT DATA (told to Gustavo, 25/11/2026; Notion task):** confirm date and exact name, then change `company` in `experience.ts`, the "Now" line and the docs.
- ~~**01/12/2026, Aoop start date (ADR-047):**~~ done on 02/12/2026 (first day), Part 48, ADR-054: `upcoming` removed and the "Now" line rewritten. Resume export without "Starting": done in Part 49. Still open: the review of the Aoop highlights once he has done real work there.

- After the clients' theses are approved by their university (expected end of Nov/2026): ask Gustavo whether he wants a line about it on the Autoria card, with his confirmation and no identifying detail.
- Support Agent v2 beyond the short version (AGENT-V2-05 prompt-injection defence, AGENT-V2-06 masking before the API call, demo): when one is merged in its repository, update the card limitations and the "Now" line here (Notion `AGENT-V2`, task AGENT-V2-09).
- English version of `docs/` is fine.

## Known caveats

- First request to an unknown project slug may return HTTP 200 with the not-found page (`noindex`); later requests return 404 (Next 16 + Cache Components). See ARCHITECTURE.md.
- 404 pages use the site title, not "Page not found" (ADR-026).
- Code excerpts on the Autoria em Forma page have comments translated to English (disclosed in each fidelity note).

## Prompt for a new chat

```
Vamos continuar a construção do meu portfólio (Gustavo Rodrigues).
Repositório: github.com/gustavogg99-ctrl/Portfolio.

Clone o repositório e leia, nesta ordem: AGENTS.md, docs/ROADMAP.md,
docs/SOURCES.md, docs/DECISIONS.md, docs/ARCHITECTURE.md.
O ROADMAP tem o estado atual, as pendências e a forma de trabalho combinada;
siga-o à risca, incluindo a seção "Handoff" (troca de chat a cada 3 partes).
O projeto no Notion é "Portfólio pessoal (site)" (PORTFOLIO) na minha
GG — Central de Projetos.

Confirme que leu, resuma o estado em 5 linhas e me pergunte o primeiro
item pendente do ROADMAP (se for a reavaliação do portfólio do Gustavo
Setubal, só peça o link do site dele).
```
