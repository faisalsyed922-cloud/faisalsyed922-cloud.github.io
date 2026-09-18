# Design brief — faisalsyed922-cloud.github.io

One page, plain HTML + CSS, no JavaScript, no images, mobile-first. Content from `content_brief.md` only.

## Concept

A manuscript page. The subject is math, religious studies, and Middle East policy research, with Arabic, Hebrew, and Latin as working languages. The page borrows from a codex: a narrow marginal column holds dates, a wide column holds text, and thin rules divide sections. It is quiet, typographic, and text-first.

## Palette (4 colors, WCAG contrast measured against the ground)

| Role | Light | Dark (`prefers-color-scheme`) | Contrast on ground (light / dark) |
|---|---|---|---|
| Ground | `#F5F0E6` | `#17150F` | — |
| Ink (body, headings) | `#1C1A16` | `#EDE6D6` | 15.30 / 14.68 (AA and AAA) |
| Muted (dates, metadata) | `#5B5548` | `#B0A794` | 6.52 / 7.65 (AA) |
| Accent (links, rules' highlight, focus ring) | `#8A2D18` | `#E0906F` | 7.49 / 7.29 (AA) |

Rules and borders reuse Muted at reduced opacity. No gradients.

## Type

- One system serif stack: `Charter, "Iowa Old Style", "Palatino Linotype", Palatino, Georgia, "Noto Serif", serif`. No webfont downloads.
- Four sizes, fluid via `clamp()`:

| Use | Size | Line height |
|---|---|---|
| Name (`h1`) | `clamp(2rem, 6vw, 3.25rem)` | 1.1 |
| Section labels (`h2`), small caps, letterspaced | `0.85rem` | 1.3 |
| Body and item titles | `1.0625rem` (17px) | 1.6 |
| Metadata (dates, places) | `0.875rem` | 1.5 |

- Body measure capped near 62ch.

## Section order and layout

1. **Header:** name (`h1`), one line: "Mathematics and Religious Studies, Kenyon College", then the 2-sentence bio from the brief. Links: GitHub, LinkedIn. No email, no phone.
2. **Research:** the Jewish messianic movements paragraph.
3. **Experience:** six entries, reverse chronological.
4. **Education and Involvement:** Kenyon degrees, GPA, ACT, SIE, KEEP; Finance Club board.
5. **Skills and Languages:** two short lists.
6. **Projects:** the two GitHub repos, each with its description.
7. **Footer:** GitHub and LinkedIn links.

**At 375px:** a single column. Each entry stacks: date and place in muted small type on the line above the title, then the bullets. Section labels sit above their content.

**At 1280px:** a two-column grid, with a 10rem marginal column on the left for section labels and dates and the text column (max ~62ch) on the right, centered as one block about 46rem wide. A hairline rule sits above each section.

## Signature element

**The languages line, written in native scripts.** Under the bio: `اردو · हिन्दी · العربية · فارسی · עברית · Latina`, each tagged with the correct `lang` and `dir` attribute so screen readers pronounce them properly. This is a plain text line that relies on system fonts for Arabic, Devanagari, and Hebrew. It needs no JavaScript and no image. It also shows something true about the work: the research uses primary sources in these languages.

Fallback: if a script's glyphs are missing on a device, the Latin name of the language follows each in a `title` attribute and the plain-text list below (Skills and Languages) still carries it.

## What I am deliberately NOT doing, and why

- **No hero gradient, no three-icon row, no testimonials, no stock buttons.** These signal a template. The page is text because the content is credentials and reading.
- **No photo.** You said no; it also keeps the page light.
- **No JavaScript and no dark-mode toggle.** Dark mode follows the system through CSS only.
- **No webfonts.** They add a render-blocking request and page weight for little gain.
- **No animation.** A single `:focus-visible` outline in the accent color is the only interactive styling beyond link underlines.
- **No skill bars or self-ratings.** They are unsourced.
- **No phone, no email.** Per your decision.

## Rejected option

A dense CV-style table layout (columns for date, role, place). It is faster to scan on desktop but breaks at 375px and reads like a resume PDF. The marginal-column layout keeps the same information and collapses cleanly to one column.

## Page requirements carried into the build

- One `h1`; `header`, `main`, `section`, `footer`; headings in order.
- Visible `:focus-visible` outline on all links; touch targets at least 44px tall for the two header links.
- `<title>`: "Faisal Syed — Mathematics and Religious Studies" (under 60 characters).
- Meta description 120–160 characters, canonical link, Open Graph tags (no `og:image`, since there is no picture), JSON-LD `Person` with `sameAs` for GitHub and LinkedIn, `alumniOf` left off until the degree is complete (currently a student, per the brief).
- Total page weight well under 500 KB (expected under 15 KB).
