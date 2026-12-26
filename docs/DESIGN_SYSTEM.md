# Design System

## 1. Design concept

**Academic Minimalism** is the agreed design concept for Ribin Seo Academic Website. Do not replace it with another concept without user approval. The visual system supports **Entrepreneurship, Innovation & Organizational Transformation** / **기업가정신, 혁신 및 조직 전환**.

Apply these principles consistently to English and Korean pages:

- Academic credibility.
- Visual sophistication.
- Functional clarity.
- Restrained visual expression.
- Content-centered hierarchy.
- Generous whitespace.
- Bilingual consistency.
- Accessibility and responsiveness.

This document is a future implementation specification. No CSS, image files, or UI implementation is created in STEP 7-C.

## 2. Color palette

| Role | Color | Hex |
| --- | --- | --- |
| Primary | Deep Academic Navy | `#172C3E` |
| Primary | Slate Blue | `#526779` |
| Primary | Muted Gold | `#AE9565` |
| Primary | Dark Bronze | `#80683D` |
| Primary | Warm Ivory | `#F5F5F2` |
| Primary | Pure White | `#FFFFFF` |
| Functional | Border | `#D5DCE1` |
| Functional | Subtle Surface | `#E8EEF3` |
| Functional | Success | `#276144` |
| Functional | Error | `#9B3030` |

Use Muted Gold for decorative accents. For small accent text, use Dark Bronze or another palette color with sufficient contrast against the actual background. Validate actual color contrast after implementation; the palette alone does not establish accessibility compliance.

## 3. Typography

| Language | Role | Font stack |
| --- | --- | --- |
| English | Heading | Libre Baskerville, Georgia, serif |
| English | Body | Inter, Arial, sans-serif |
| Korean | Heading | Noto Serif KR, Batang, serif |
| Korean | Body | Noto Sans KR, Malgun Gothic, sans-serif |

| Level | Size |
| --- | --- |
| Display | 48–64px on desktop, responsively scaled on smaller screens |
| H1 | 36–42px |
| H2 | 28–32px |
| H3 | 20–24px |
| Body | 16–17px |
| Small | 14px |
| Caption | 12–13px |

| Text | Line height |
| --- | --- |
| English body | 1.65–1.75 |
| Korean body | 1.75–1.85 |
| Headings | 1.2–1.4 |

Consider font licensing and loading performance. Define fallback fonts so that all content remains readable if external font loading fails. Font delivery details are not finalized by this specification.

## 4. Profile photograph

Use the original photograph supplied by the user. Target asset path: `assets/images/ribin-seo-profile.webp`.

| Device | Display size |
| --- | --- |
| Desktop | 168 × 168px |
| Tablet | 144 × 144px |
| Mobile | 120 × 120px |

Preserve the original image's aspect ratio. Do not regenerate the photograph, retouch appearance, or perform unnecessary cropping. If the original is not square, preserve its proportions within the specified display area rather than distorting it; seek review if a different presentation is needed.

On Home, give the researcher's name, affiliation, and academic identity greater visual importance than the photograph. Provide suitable accessible alternative text. No image is generated, modified, or uploaded during STEP 7-C.

## 5. Layout and spacing

| Property | Specification |
| --- | --- |
| Maximum content width | 1200px |
| Desktop grid | 12 columns |
| Grid gap | 24–32px |
| Desktop horizontal padding | 48px |
| Mobile horizontal padding | 20px |
| Major section spacing | 64–80px |
| Subsection spacing | 24–40px |
| Card padding | 24px |
| Border radius | 4–6px |
| Shadow | Minimal |
| Transition duration | Approximately 180ms |

Spacing tokens: **4px, 8px, 16px, 24px, 32px, 48px, 64px, 80px**.

Keep content widths flexible on small screens and prevent horizontal scrolling. Respect reduced-motion preferences when implementing transitions.

## 6. Responsive breakpoints

| Category | Viewport width |
| --- | --- |
| Desktop | 1200px and above |
| Small Desktop | 992–1199px |
| Tablet | 768–991px |
| Mobile | 767px and below |

Validate desktop, tablet, and mobile rendering, including content clipping and overflow. The photograph sizes are specified for Desktop, Tablet, and Mobile; no separate Small Desktop photograph size has been agreed. Resolve that detail during implementation without inventing a new fixed requirement here.

## 7. Navigation

Main navigation, in order:

1. Home / 홈
2. About / 연구자 소개
3. Research / 연구 분야
4. Publications / 연구성과
5. Teaching / 교육
6. Engagement / 학술·대외 활동
7. News / 소식

Utility navigation:

- CV / 학술 이력
- Contact / 연락처
- English / 한국어 language switch

Clearly indicate the current page. Provide accessible collapsible navigation on mobile, including keyboard operation and visible focus. The language switch must lead to the corresponding page in the other language. See [Information architecture](INFORMATION_ARCHITECTURE.md) for exact routes.

## 8. Shared UI components

Reuse common components across both languages. The following usage principles apply without finalizing unspecified behavior or visual variants:

| Component | Design and usage principle |
| --- | --- |
| Global header | Provide a consistent researcher/site identity and access to shared navigation. |
| Global navigation | Preserve the agreed menu order and make the active page clear. |
| Language switcher | Use English / 한국어 labels and preserve the current page's counterpart. |
| Profile introduction | Prioritize name, verified affiliation, and academic identity; keep the photograph compact. |
| Researcher profile links | Reuse the supplied official profile references consistently after verification. |
| Research stream component | Present the five agreed streams consistently and associate related publications. |
| Publication list item | Preserve official bibliography and expose relevant DOI/publisher links. |
| Search and filter interface | Clearly label search, filters, and ordering controls; support accessible interaction. |
| Academic appointment timeline | Present verified career information from the shared authoritative data. |
| Course information component | Reuse verified course information without private student data. |
| Academic engagement list | Organize verified academic and professional activities consistently. |
| News item | Reuse shared news records for highlights and the News page. |
| Primary and secondary buttons | Establish clear action hierarchy, readable contrast, and visible focus. |
| Breadcrumbs where appropriate | Clarify location where useful without inventing additional page levels. |
| Global footer | Maintain a consistent shared ending across English and Korean pages. |
| Empty state and error state | Explain missing results or errors clearly and accessibly; never fabricate content. |

## 9. CSS architecture

Use the following shared files under `assets/css/` as the baseline:

| File | Responsibility |
| --- | --- |
| `tokens.css` | CSS Custom Properties for shared design values |
| `base.css` | Base document, typography, and element styling |
| `layout.css` | Common containers, grid, and page structure |
| `components.css` | Shared UI components |
| `pages.css` | Page-specific presentation where necessary |
| `responsive.css` | Responsive adaptations |

Manage colors, fonts, spacing, border radii, and layout settings through CSS Custom Properties. Do not create actual CSS files in the current stage.
