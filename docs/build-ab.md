# Build A/B — Portfolio

[Layout A · Project-first](https://vvm3-it.github.io/is117-career-research/portfolio/a.html) · [Layout B · Résumé-first](https://vvm3-it.github.io/is117-career-research/portfolio/b.html) · [Repository](https://github.com/vvm3-IT/is117-career-research)

Both versions use the same project evidence, résumé and profile links. A puts the three case-study links on the homepage. B starts with a résumé summary and uses a separate Projects page. Both retain Projects and Résumé in the header.

## Setup

Clone [the portfolio repository](https://github.com/vvm3-IT/is117-career-research), run `npm ci` and `npm run docs:dev`, then open `http://localhost:5173/is117-career-research/portfolio/a.html` or replace `a.html` with `b.html`. The static portfolio files are in `docs/public/portfolio/`. Run `npm run docs:build` to build locally. The existing GitHub Actions workflow publishes VitePress and the portfolio together.

## Checks

| Same task in both layouts | Layout A | Layout B |
|---|---|---|
| Find Quiet Reps and Campus Marketplace | Source check passed. Both case studies link directly from home. | Source check passed. Projects leads to a page containing both case studies. |
| Find my group contribution | Source check passed. The Marketplace case study describes my work and links its evidence. | Source check passed via the same case study. |
| Find the résumé and its PDF | Source check passed. Header links to résumé HTML with a PDF download. | Source check passed. Header and summary link to the same résumé. |
| Find both profiles and all three code repositories | Source check passed. Header links point to the supplied profiles and case studies link to each repository. | Source check passed. Same profile and repository destinations. |

These checks inspected HTML links, case-study anchors, and the PDF file signature. On December 3, both layout homepages, the shared case studies, and the résumé HTML loaded on GitHub Pages. The live résumé displayed its PDF download link. Signed-out external navigation, mobile and keyboard walkthroughs, and PDF text selection remain to be checked. [Chase’s first walkthrough](https://github.com/vvm3-IT/is117-career-research/issues/7#issuecomment-7462108029) found the case studies, contribution, résumé PDF, GitHub profile and repositories, and identified the missing target role. See [the revisions and retry status](./improve.md). [Review request and results thread](https://github.com/vvm3-IT/is117-career-research/issues/6#issuecomment-7389439514). Professor Williams was emailed on December 3 about arranging an alternate reviewer if needed.

## Version choice

Choice: **A, Project-first**, consistent with Part 2. The intended reader can open either featured case study directly from the homepage, and the résumé stays in the header. B gives the reader education and skills sooner. Chase’s walkthrough supported keeping A.

## Work and AI assistance

Quiet Reps credits Varnit with the brand decisions and the original manual checks he reported. The Marketplace case study credits his assigned research and positioning workstream and describes its AI-assisted preparation. Codex built the A/B pages, drafted a public résumé for this checkpoint, and inspected the links and case-study anchors. The group published working marketplace demos. The proposed AI-helper evaluation remains planned.

## Feedback decisions

| Issue | Decision and reason |
|---|---|
| [#4](https://github.com/vvm3-IT/is117-career-research/issues/4) | Implemented in the Plan. Keep eight supported and two unsupported questions so the future helper is evaluated for both accuracy and fallback. Helper implementation and evaluation are deferred. |
| [#5](https://github.com/vvm3-IT/is117-career-research/issues/5) | Implemented in the Plan. Trace the LLM workflow requirement into the helper and its proposed test because it gives the reader a direct evidence-to-design path. |
| [#6](https://github.com/vvm3-IT/is117-career-research/issues/6) | Carry the review forward into a matched A/B walkthrough. The first walkthrough is recorded in issue #7. |

[Plan change for #4 and #5](https://github.com/vvm3-IT/is117-career-research/commit/d061cf098e300f73d8991aa5272e647d9f51e1bc). Both issues were already closed when inspected and had no recorded replies or reviewer retries.

[Return to the evolving record](https://vvm3-it.github.io/is117-career-research/)
