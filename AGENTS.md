# Codex Project Instructions

## Project overview

Ribin Seo Academic Website is the bilingual academic portfolio and research website of Ribin Seo, Ph.D. (서리빈). Repository: `ribinseo/ribinseo.github.io`. Public URL: https://ribinseo.github.io/. Development takes place in the Codex Cloud environment named **Ribin Seo Academic Website**. The deployment target is GitHub Pages, sourced from the `main` branch at the repository root.

Use HTML5, CSS3, Vanilla JavaScript, Python 3, and JSON for a static website with content–presentation separation. Python generates publishable HTML from shared templates and structured data. Preserve the academic identity **Entrepreneurship, Innovation & Organizational Transformation** / **기업가정신, 혁신 및 조직 전환** and the **Academic Minimalism** design concept.

## Required project documentation

Read the detailed specifications relevant to every development task before making changes:

- [Project specification](docs/PROJECT_SPECIFICATION.md): objectives, technical architecture, content data, capabilities, SEO, and version priorities.
- [Design system](docs/DESIGN_SYSTEM.md): visual concept, colors, typography, profile photograph, layouts, components, and CSS architecture.
- [Content guidelines](docs/CONTENT_GUIDELINES.md): academic identity, approved research taxonomy, draft research statements, source verification, bibliography, and privacy.
- [Information architecture](docs/INFORMATION_ARCHITECTURE.md): bilingual routes, navigation labels, page contents, layout patterns, and shared data relationships.

These documents describe the agreed development target, not proof that features or academic facts have already been implemented or verified.

## Development principles

- Maintain the agreed Academic Minimalism design.
- Develop and maintain English and Korean pages to equal functional and content standards. English is the default language.
- Keep each academic fact in a single authoritative data source; do not duplicate it manually across pages.
- Reuse shared templates, CSS, JavaScript, and structured content data. Regenerate generated HTML from shared templates and data wherever possible.
- Avoid unnecessary frameworks and external dependencies. Prefer the Python standard library.
- Do not change the basic project architecture without user approval.
- Do not modify or delete files outside the authorized task scope.
- Do not treat planned directories, features, or sample schemas as permission to implement them in a documentation-only task.

## Academic integrity and privacy

- Never fabricate publications, degrees, appointments, affiliations, academic activities, or citation metrics.
- Do not publish unverified information. Verify the current appointment and affiliation against official institutional sources before publication.
- Obtain user approval before including unpublished manuscripts, undisclosed research models, research data, or private findings.
- Preserve official publication titles, author order, journal names, and DOIs.
- Never store private personal information, API keys, secrets, or nonpublic student information in the repository.
- Write all data and development documents with the expectation that a public repository makes them externally readable, including files absent from website navigation.
- Follow the source, permission, and prepublication review rules in the content guidelines.

## Testing and validation

As appropriate to the development stage, verify:

- HTML, CSS, and JavaScript validity.
- JSON syntax and UTF-8 encoding.
- Correspondence between English and Korean content.
- Internal links, external URL formats, and image/static asset paths.
- Desktop, tablet, and mobile rendering.
- JavaScript runtime errors, horizontal overflow, and clipped content.
- Keyboard navigation and web accessibility.
- Git diff and the authorized change scope, including complete contents of untracked files.

Never report a check as passed unless it was actually performed. Distinguish PASS, FAIL, and NOT TESTED, and explain limitations.

## Git and deployment policy

- Base development on `main`; use Codex's isolated workspaces and development branches.
- Do not push directly to `main` without user approval.
- Submit changes for review through a Pull Request before integration.
- Do not merge or change GitHub Pages settings without user approval.
- The STEP 7-C prohibition on commits, pushes, Pull Requests, and merges was a temporary restriction limited to initial documentation authoring and validation. Once the user approves documentation registration, commits, development-branch pushes, and documentation-only Pull Request creation are permitted within the approved scope; merging still requires user approval.
- In subsequent development stages, apply that stage's approved task scope. Do not exceed the approved scope or advance automatically to the next stage.
- At completion, report changed files, validation results, discovered problems, and remaining tasks.
- Do not advance automatically from STEP 7-C to STEP 7-D. Continue only after user review and approval.
