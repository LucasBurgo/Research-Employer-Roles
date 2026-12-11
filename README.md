# Career research mini-site

A standalone, responsive public research artifact for Lucas Burgo's portfolio. It compares three original employer role sources and connects two career directions to practical portfolio evidence. The full personal comparison and reflection belong in private Canvas work.

## Files

- `index.html`: complete semantic page with role responsibilities, skills, direction comparison, next steps, and source limitations.
- `styles.css`: white/navy/cobalt presentation, responsive layouts, keyboard focus, skip links, and print styles.
- `research.json`: portable public source data checked December 11, 2026.

The site needs no framework, packages, build step, JavaScript, account, form, analytics, or external assets.

## Serve independently

From this directory, use an available Python interpreter:

```sh
python -m http.server 4320 --bind 127.0.0.1
```

Open `http://127.0.0.1:4320/`. Keep that foreground server in its terminal; stop it with Ctrl+C. If the port is already occupied, choose an unused port. The portfolio links use its published address so they also work when this folder is served on its own.

## Portfolio integration

The parent portfolio build copies this directory into `dist/career-research/`. Its hosted path is `/career-research/`. The page has its own navigation and links to the portfolio home, `/research/`, the [career research repository](https://github.com/LucasBurgo/Research-Employer-Roles), and the [portfolio source](https://github.com/LucasBurgo/lucas-burgo-portfolio).

## Evidence and limits

Responsibilities are paraphrases of original employer postings. The selected research reference is Anthropic's Applied AI Engineer, Enterprise role. These are longer-term research examples, not a claim that Lucas meets professional requirements.

Lucas confirmed that the portfolio should emphasize both application development and business/technology implementation. The two directions are presented equally; the selected posting is a research example rather than a claimed job match.

Anthropic's original application page loaded on the research date. Palantir and JPMorganChase supplied indexed original content, but direct retrieval was limited. Their active hiring status was not confirmed. Original pages govern current requirements and availability; this site does not promise open vacancies or fixed deadlines.

## Review

Check the page at 320px and desktop width, follow its internal anchors and sources, and use Tab to reach both skip links and the navigation. Compare the public claims with `research.json` and the original employer sources. The three near-term checks on the page are practice criteria, not a record of newly completed human review.

Changes in this folder do not alter the creative game or Harbor Helpers application.
