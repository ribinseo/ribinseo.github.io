# Project Specification

## 1. Project baseline and scope

| Item | Agreed specification |
| --- | --- |
| Project name | Ribin Seo Academic Website |
| Website type | Academic Portfolio & Research Website |
| Repository | `ribinseo/ribinseo.github.io` |
| Website URL | https://ribinseo.github.io/ |
| Development environment | Codex Cloud |
| Environment name | Ribin Seo Academic Website |
| Base branch | `main` |
| Hosting | GitHub Pages |
| Deployment source | `main` branch, repository root |
| Researcher | Ribin Seo, Ph.D. / 서리빈 |
| Current appointment, design baseline | Assistant Professor, Soongsil University |
| Korean affiliation, design baseline | 숭실대학교 벤처중소기업학과 조교수 |
| Academic identity | Entrepreneurship, Innovation & Organizational Transformation |
| Korean academic identity | 기업가정신, 혁신 및 조직 전환 |
| Design concept | Academic Minimalism |
| Languages | English and Korean, with English as the default |
| Development stack | HTML5, CSS3, Vanilla JavaScript, Python 3, JSON |
| Architecture | Static website with content–presentation separation |

The appointment and affiliation above are supplied project design baselines. Compare them with official institutional records before publishing them as current facts. This document records requirements; it does not claim deployment settings, academic facts, or planned functionality have been independently verified.

The initial STEP 7-C documentation authoring and validation scope was limited to `AGENTS.md` and the four specifications in `docs/`, with no website implementation, changes to existing `index.html` or `README.md`, package installation, Cloud/network setting changes, or deletion of existing files. Its prohibition on commits, pushes, Pull Requests, and merges was temporary and limited to that initial authoring and validation process. Once the user approves documentation registration, commits, development-branch pushes, and documentation-only Pull Request creation are permitted within the approved scope; merging still requires user approval. In subsequent development stages, apply that stage's approved task scope. Do not exceed the approved scope or advance automatically to the next stage, including STEP 7-D, without user review and approval.

## 2. Project objectives

- International academic visibility.
- Academic identity and research communication.
- Research publication discoverability.
- Teaching portfolio management.
- Academic and professional engagement.
- Research collaboration and academic networking.
- Long-term AI-assisted maintenance.

## 3. Technical architecture

- Serve a static website through GitHub Pages.
- Use HTML5, CSS3, and Vanilla JavaScript for the presentation and client functionality.
- Use Python 3 for static page generation and data validation, preferring its standard library.
- Manage shared content in JSON as a Single Source of Truth.
- Reuse common HTML templates, a common CSS design system, and common JavaScript functionality.
- Generate parallel English and Korean pages from shared templates and data.
- Design the build scripts to generate English and Korean HTML deterministically. The generated static HTML must be directly serviceable by GitHub Pages.
- Do not introduce a server-side database, React, Next.js, or other complex web frameworks in the initial implementation.
- Do not change the basic architecture without user approval.

Keep content separate from presentation. Where HTML is generated, regenerate it from common templates and data wherever possible rather than maintaining duplicate academic content manually.

## 4. Planned repository structure

The following is the agreed development target, not a request to create these files during STEP 7-C:

```text
/
├── index.html
├── about.html
├── research.html
├── publications.html
├── teaching.html
├── engagement.html
├── news.html
├── cv.html
├── contact.html
├── ko/
│   ├── index.html
│   ├── about.html
│   ├── research.html
│   ├── publications.html
│   ├── teaching.html
│   ├── engagement.html
│   ├── news.html
│   ├── cv.html
│   └── contact.html
├── assets/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── documents/
├── data/
├── templates/
├── scripts/
├── docs/
│   ├── PROJECT_SPECIFICATION.md
│   ├── DESIGN_SYSTEM.md
│   ├── CONTENT_GUIDELINES.md
│   └── INFORMATION_ARCHITECTURE.md
├── AGENTS.md
├── README.md
├── sitemap.xml
├── robots.txt
├── 404.html
└── favicon.ico (or a suitable favicon resource)
```

The target comprises nine English and nine corresponding Korean core pages, 18 in total. Explain any implementation need to change this structure and obtain user approval before changing the agreed target.

## 5. Shared content data

| Planned source | Content responsibility |
| --- | --- |
| `data/profile.json` | Shared researcher profile, education, and academic appointments |
| `data/research.json` | Research agenda, five research streams, and relationships to publications |
| `data/publications.json` | Publication records and shared bibliographic information |
| `data/books.json` | Books and edited volumes |
| `data/teaching.json` | Teaching information |
| `data/engagement.json` | Academic and professional engagement |
| `data/awards.json` | Awards and honors |
| `data/news.json` | News and highlights |

Education and academic careers belong in the shared profile data or a clearly separated single authoritative data file. Keep English and Korean descriptions within the same data record. Do not alter official bibliographic metadata arbitrarily by language. No JSON files or new field schemas are implemented or finalized at this stage.

See [Information architecture](INFORMATION_ARCHITECTURE.md) for cross-page reuse and [Content guidelines](CONTENT_GUIDELINES.md) for research taxonomy, verification, bibliography, and publication permissions.

## 6. Publication management

Design the initial version to support:

- Search by publication title, author, journal name, and keywords.
- Filter by publication year, publication type, and research area.
- Sort newest first and oldest first.
- Link to DOIs and publisher pages.
- Mark selected research outputs.
- Automatically associate related publications with research streams.

Treat APA citation copying, BibTeX provision, permission-cleared abstract display, and links to publicly shareable full-text files as extension features. Their inclusion in information architecture is not a claim of initial implementation or permission to publish copyrighted material.

## 7. Academic profile integration

Preserve the supplied official researcher profile addresses:

| Profile | URL |
| --- | --- |
| Official Faculty Profile | https://ensb.ssu.ac.kr/교수진소개/전임교수/서리빈-교수/ |
| Google Scholar | https://scholar.google.com/citations?user=RgiEUoAAAAAJ&hl=ko |
| ORCID | https://orcid.org/0000-0001-9769-1765 |
| Scopus | https://www.scopus.com/authid/detail.uri?authorId=57210834535 |
| Web of Science | https://www.webofscience.com/wos/author/record/Y-5177-2018 |
| LinkedIn | https://www.linkedin.com/in/ribinseo/ |

These are supplied references for subsequent verification. Do not invent citation metrics or represent live data integration as already implemented. Use verified researcher information for any published profile claims.

## 8. SEO and accessibility

- Unique page titles and meta descriptions.
- Semantic HTML and correct HTML `lang` attributes.
- Canonical URLs.
- `hreflang` for corresponding English and Korean pages.
- Open Graph metadata.
- Structured data based on verified researcher information.
- XML sitemap and `robots.txt`.
- Accessible image alternative text.
- Keyboard navigation and visible focus indicators.
- Responsive design.
- Respect for reduced-motion preferences.
- WCAG AA accessibility as the implementation target, subject to actual validation.

## 9. Development priorities

### Version 1.0

- All 18 English and Korean core pages.
- Shared design system.
- Actual user-provided profile photograph.
- Academic identity and the five research streams.
- Research output database.
- Publication search and filtering.
- Academic career information.
- Teaching and academic/professional engagement.
- External researcher profiles.
- Responsive design and basic SEO.

### Version 2.0

- APA and BibTeX citation features.
- Public CV PDF.
- Bibliographic enrichment.
- Evaluation of Google Sheets integration.
- Research output update automation.

### Version 3.0

- Verifiable research impact metrics.
- Research output visualizations.
- Optional personal domain and visitor analytics.

These priorities specify future work only. Do not implement them during the documentation step or finalize unspecified design decisions without user review.

## 10. Development governance

Follow [AGENTS.md](../AGENTS.md) for validation, scope control, and Git policy. Base development on `main`, use an isolated development workspace/branch, and review changes through a Pull Request before integration. Direct pushes to `main`, merges, and GitHub Pages setting changes require user approval. The temporary STEP 7-C restrictions applied only to initial documentation authoring and validation. After user approval of documentation registration, commits, development-branch pushes, and documentation-only Pull Request creation are permitted within the approved scope. Apply each subsequent stage's approved scope and do not advance automatically to the next stage.
