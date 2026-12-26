# Information Architecture

## 1. Bilingual website architecture

- Default English website: https://ribinseo.github.io/
- Korean website: https://ribinseo.github.io/ko/
- Nine English and nine Korean core pages, 18 total.
- Shared templates, design, and authoritative content data.
- Language switching leads to the corresponding page in the other language.
- Maintain functional parity between English and Korean pages.
- Preserve semantic correspondence while retaining official bibliographic information.

Both languages communicate **Entrepreneurship, Innovation & Organizational Transformation** / **기업가정신, 혁신 및 조직 전환** through **Academic Minimalism**.

The routes and content below are agreed development targets. They are not claims that the pages currently exist. The English Home route `/` is served by `index.html`; `/ko/` corresponds to `ko/index.html`.

## 2. Final navigation and page contents

The first seven pages belong to main navigation. CV and Contact belong to utility navigation, alongside the **English / 한국어** language switch.

| Order | English label | Korean label | English route | Korean route |
| --- | --- | --- | --- | --- |
| 1 | Home | 홈 | `/` | `/ko/` |
| 2 | About | 연구자 소개 | `/about.html` | `/ko/about.html` |
| 3 | Research | 연구 분야 | `/research.html` | `/ko/research.html` |
| 4 | Publications | 연구성과 | `/publications.html` | `/ko/publications.html` |
| 5 | Teaching | 교육 | `/teaching.html` | `/ko/teaching.html` |
| 6 | Engagement | 학술·대외 활동 | `/engagement.html` | `/ko/engagement.html` |
| 7 | News | 소식 | `/news.html` | `/ko/news.html` |
| 8 | CV | 학술 이력 | `/cv.html` | `/ko/cv.html` |
| 9 | Contact | 연락처 | `/contact.html` | `/ko/contact.html` |

### Home / 홈

- Academic Identity
- Research Agenda
- Selected Publications
- Recent Highlights
- Researcher Profiles

### About / 연구자 소개

- Academic Biography
- Academic Appointments
- Education
- Awards & Honors

### Research / 연구 분야

- Research Statement
- Five Research Streams
- Publicly Disclosable Research Projects
- Research Collaboration

Use the exact five-stream taxonomy and keywords in [Content guidelines](CONTENT_GUIDELINES.md#3-research-streams). Associate relevant publications from shared data; do not duplicate their bibliographic records.

### Publications / 연구성과

- International Journal Articles
- Domestic Journal Articles
- Books & Edited Volumes
- Search, Filtering and Sorting
- Citation and DOI Features

Version 1.0 supports the publication search/filter/sort and DOI/publisher linking requirements. APA copying and BibTeX remain extension features in the Version 2.0 priorities. Permission-cleared abstracts and public full-text links are also extension features. See [Project specification](PROJECT_SPECIFICATION.md#6-publication-management) for scope.

### Teaching / 교육

- Teaching Philosophy
- University Courses
- Educational Initiatives
- Teaching Awards

### Engagement / 학술·대외 활동

- Academic Leadership
- Editorial & Reviewing
- Industry Engagement
- Policy & Advisory

### News / 소식

- New Publications
- Awards & Recognition
- Academic Events

### CV / 학술 이력

- Online Curriculum Vitae
- Downloadable Public CV when available

The public CV PDF belongs to Version 2.0 priorities. Do not invent a download or publish a private CV before an approved public file is available.

### Contact / 연락처

- Institutional Contact
- Research Collaboration
- Researcher Profiles

All page content remains subject to source verification, privacy, and publication permission rules in [Content guidelines](CONTENT_GUIDELINES.md). An agreed section does not authorize invented content to fill it.

## 3. Page layout patterns

| Pattern | Name | Pages in both languages |
| --- | --- | --- |
| A | Academic Profile | Home, About, Contact |
| B | Editorial Content | Research, Teaching, Engagement, News |
| C | Academic Database | Publications, CV |

Reuse the shared components and responsive design rules in [Design system](DESIGN_SYSTEM.md). Do not finalize additional layout patterns during this documentation step.

## 4. Home page content hierarchy

Preserve this display order:

1. Global Navigation
2. Academic Identity and compact profile photograph
3. Researcher Profiles
4. Research Agenda
5. Selected Publications
6. Recent Highlights
7. Global Footer

The name, affiliation, and academic identity must have greater visual prominence than the photograph. Photograph display sizes are defined in the design system.

## 5. Cross-page data relationships

| Authoritative source | Shared use and relationship |
| --- | --- |
| `data/profile.json` | Researcher information shared by Home, About, CV, and Contact |
| `data/publications.json` | Research outputs shared by Home, Research, Publications, and CV |
| `data/research.json` | Research streams and their relationships to relevant publications |
| `data/teaching.json` | Shared by Teaching and CV |
| `data/engagement.json` | Shared by Engagement and CV |
| `data/awards.json` | Shared by About, CV, and News when needed |
| `data/news.json` | Shared by Home and News |

Do not manually repeat identical data in individual pages. Use common records, templates, and generated HTML for both languages. `data/books.json` is also a required planned shared source for Books & Edited Volumes, as listed in the project specification; its exact record relationships and field schema are not finalized here.

Education and appointments are managed in shared profile data or a clearly separated single authoritative file. English and Korean descriptions belong in the same data record. Determine detailed schemas during the authorized content database stage, preserving Single Source of Truth and the agreed architecture.

## 6. Implementation boundary

STEP 7-C creates specifications only. Do not create any of the planned HTML, CSS, JavaScript, JSON, or image assets in this step. Further development, including STEP 7-D, requires user review and approval.
