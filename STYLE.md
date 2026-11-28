# Style guide

The site is **dark-only**: a near-black canvas, gray surfaces and borders, and two accents taken from
the World Anchor logo, brightened. All of it is implemented in
[`assets/css/extended/theme.css`](assets/css/extended/theme.css); fonts are in
[`fonts.css`](assets/css/extended/fonts.css).

Contrast ratios below are WCAG 2.x calculations made while building this guide (not published
values). Levels: AAA ≥ 7:1, AA ≥ 4.5:1, non-text ≥ 3:1.

## Colors

### Surfaces and text

| Token | Hex | Use | Contrast on canvas |
|---|---|---|---|
| `--theme` | `#08090c` | Page canvas, header, footer | — |
| `--entry` | `#111318` | Cards, TOC, code blocks | — |
| `--code-bg` | `#181b21` | Inline code, table header, profile buttons | — |
| `--tertiary` | `#22262d` | Copy button, hover fills | — |
| `--primary` | `#e9edf2` | Headings, nav, labels | 16.9:1 AAA |
| `--content` | `#d9dee5` | Body text | 14.7:1 AAA |
| `--secondary` | `#aab2bd` | Dates, meta, captions, icons at rest | 9.3:1 AAA |

The canvas is near-black (1.05:1 from pure `#000`) with a barely-there cool tint, so it reads as black
while keeping shadows and raised surfaces visible. Text is off-white, never pure white.

### Accents

| Token | Hex | Contrast on canvas |
|---|---|---|
| `--blue` / `--blue-hover` | `#4db8ff` / `#8fd3ff` | 9.1:1 / 12.3:1 |
| `--green` / `--green-hover` | `#3fd68a` / `#7fe5ad` | 10.6:1 / 13.0:1 |
| `--blue-tint` / `--green-tint` | `#101e29` / `#0f221b` | Backgrounds (12% accent over canvas) |
| `--on-accent` | `#08090c` | Text on blue or green fills (never white) |
| `--logo-blue` / `--logo-green` | `#00b2ff` / `#00e676` | 8.4:1 / 11.9:1. Decorative only: the EF monogram (favicon, social cards), more vivid than the text accents |

**Roles: blue means "you can act here", green means "category, state or emphasis".**

- **Blue:** inline links, hover states, focus rings, the active menu item, card hover edges,
  social-icon hover, button hover, pagination, text selection.
- **Green:** tag pills, list bullets, the blockquote bar, the profile subtitle, highlights,
  success states. Green never colors a link; blue never fills a tag.
- Keep accents to roughly 10% of a page. The site should read as black and gray with blue and
  green as signals.

### Borders and focus

| Token | Hex | Use |
|---|---|---|
| `--border` | `#272b33` | Card, code-block, table and TOC edges (decorative) |
| `--border-strong` | `#343a43` | Button outlines, `hr`, copy button (decorative) |
| `--border-control` | `#6b7280` | Any control identified only by its border, e.g. the search box (≥ 3:1 on every surface) |
| `--focus` | `#4db8ff` | `:focus-visible` outline: 2px solid, 2px offset (9.1:1) |

## Accessibility rules

- **Links in text are always underlined.** Blue vs body text is only 1.6:1, so color alone can't
  mark a link (WCAG 1.4.1).
- **Blue and green must differ by form, not just hue.** They're nearly identical in lightness and
  close to indistinguishable with tritanopia, so tags are pills, links are underlined, and focus
  is an outline.
- **Decorative borders may be subtle;** a border that is the only sign of a control uses
  `--border-control`.
- **Every interactive element shows the blue focus outline** (outline, not box-shadow, so it
  survives Windows high-contrast mode).
- **`prefers-contrast: more`** brightens muted text, borders and link underlines.

## Typography

Open Sans for all text (self-hosted, weights 300–800); code uses a monospace stack
(`ui-monospace, Cascadia Code, Source Code Pro, Menlo, Consolas, …`) because code needs aligned
characters.

| Role | Size (phone → desktop) | Weight | Line height |
|---|---|---|---|
| Profile name | 45 → 55px | 700 | 1.1 |
| Post title, h1 | 37 → 44px | 700 | 1.15 |
| h2 | 31 → 35px | 650 | 1.2 |
| h3 | 26 → 28px | 600 | 1.25 |
| h4, card titles, profile subtitle | 22 → 22.5px | 600 | 1.3 |
| h5 | 18px | 600 | 1.4 |
| h6 (eyebrow label) | 15px uppercase, muted | 600 | 1.4 |
| Body | 18px | 400 (bold 650) | 1.65 |
| Meta, captions, tags | 15px | 400 (tags 600) | 1.5 |
| Tables | 16px | 400 (header 600) | 1.5 |
| Footer | 14px | 400 | 1.5 |
| Code blocks / inline code | 13px / 0.875em | 400 | 1.55 |

- Headings use a fluid scale (ratio 1.2 on phones to 1.25 on desktop) and slightly tighter
  letter-spacing at large sizes.
- Content column: 800px on desktop (`--main-width`), about 90 characters of body text per line.
  With 13px code blocks, code lines up to about 100 characters fit without scrolling. Wrap longer
  code lines (`\` continuations, one attribute or directive per line) rather than widening the
  column or shrinking the code.
- Bold is 650 rather than 700 because light text on dark looks heavier.

## Spacing

Base unit 4px: 4, 8, 12, 16, 24, 32, 48, 64px.

- Paragraphs and lists: 20px apart; list items 0.4em.
- Headings get at least 1.5× more space above than below: h2 40/12px, h3 32/8px, h4 24/8px.
- Code blocks, tables, figures and blockquotes: 24px above and below. `hr`: 48px.

## Components

- **Project box:** a post that belongs to a project (`project = 'this-site'` in front matter,
  the project's folder name under `content/projects/`) ends with an `--entry` card (`--border`
  edge) listing every post of that project in reading order: a muted label linking to the
  project, green list numbers, the other posts as underlined links and the current post in bold
  `--primary` with "(this post)". Built by `layouts/_partials/extend_post_content.html`. A
  project name that matches no project fails the build. There are no separate series any more:
  a group of posts that belong together is a project, and the project page is its front page.
  The old `/series/` URLs redirect to the matching project.
- **Blog tabs:** "All posts · Tags" across the top of the Blog page, the Tags page and each
  tag's own page, so readers can switch between them in one click.
  Tabs are 600-weight `--secondary` text on a `--border` rule; hover turns blue, and the current
  tab (or the parent tab, on a tag's page) is `--primary` with a 2px blue underline. The
  tabs are the `blog` menu in `hugo.toml`, rendered by `layouts/_partials/blog_nav.html`. Blog in
  the top menu links straight to all posts.
- **Tags page:** every tag as its colored pill with its post count (the count in regular weight),
  most used first (`layouts/tags/taxonomy.html`).
- **Projects page:** `/projects/` is a grid of cards, one per project, highest `number` first so
  the newest is top left, like the Blog page
  (`layouts/projects/list.html`). The grid fits as many 320px-or-wider columns as the content
  column holds, so one project fills the row. A card is the same `--entry` card as a post entry
  (whole card is the link, blue edge on hover): the title, a muted "year · role · N write-ups"
  line, the description, a status line (a muted "Status:" label, then the status in green, since
  status is state), and the project's tags. Projects use the same tags as posts, for their tools
  (`libFuzzer`, `Docker`) as well as their topics, so the pills have the same colors everywhere
  and a tag's page lists the project next to the posts (as an entry with its description and a
  "Project · year · role" line). Each project is a page bundle,
  `content/projects/<slug>/index.md`, with `title`, `description`, `status`, `role`, `year`,
  `tags`, `links`, `featured` and `weight` in front matter (documented at the top of
  the layout). Only list projects that exist and can be linked; no "coming soon" cards.
- **Project pages:** a project's own page (`layouts/projects/single.html`) has its tags under
  the description (where posts have theirs), then a facts card (Status, Role, Year, Links, with
  h6-style eyebrow labels in a left column that stacks on phones), then the Markdown body, then
  its write-ups in the same box its posts end with: every published post that names the
  project, in reading order (`layouts/_partials/project_writeups.html`), so a draft never gets
  linked. Project bodies use the toned-down About voice with sparse accents, and their
  headings aren't numbered. Projects stay out of the RSS feed and post numbering (`hiddenInRss`
  cascades from `content/projects/_index.md`, and `mainSections` is posts only).
- **404 page:** the big "404" in `--primary`, then two centered lines of body text (an
  encouraging line, then links to the home page, blog and resume), balanced across lines. Keep
  the tone warm, not snarky. Links are underlined like in-text links (`layouts/404.html`).
- **Profile photo:** a square headshot at `assets/img/erik.jpg`, shown as a 150px circle above
  my name on the home page (served as a 300px WebP for high-DPI screens) and used as the photo in
  the structured data. To replace it, overwrite the file with another square photo; nothing else
  changes. Check a new photo for location or camera metadata before committing it.
- **Home page tagline:** `params.tagline`, one line under the green subtitle in body-text color
  (`--content`, 20px, regular); one line on desktop, balanced across two lines on phones.
- **Home page credential line:** `profileMode.credentials` in `hugo.toml`, under the tagline in
  muted text (`--secondary`, 16px), items separated by " · ". Facts from the resume only.
  Certifications link to their Credly badge, styled like in-text links, so anyone can verify
  them in one click. The resume's Certifications line and the About page link the same badges.
- **Resume "Last updated":** `showLastmod = true` in the resume's front matter adds a muted
  "Last updated <date>" line under its description. The date comes from the last Git commit
  that touched `content/resume.md`, so it only changes when the resume does.
- **Favicon:** the EF monogram, blocky letters on a 32-unit grid in `--logo-blue` and
  `--logo-green`, on a charcoal-to-canvas gradient (`#1d212a` to `#08090c`) with a 1-unit
  `--border-strong` edge, like the site's cards, so it stays visible in dark browser tabs. Sources
  are `assets/favicon/favicon.svg` and `apple-touch-icon.svg` (square, no edge, for iOS); the files
  in `static/` (`favicon.ico` with 16, 32 and 48px, `favicon-16x16.png`, `favicon-32x32.png`,
  `apple-touch-icon.png` at 180px) are rendered from them. Redo all of them, and the monogram on
  `assets/img/social-card-base.png`, after changing the SVGs.
- **Profile buttons:** surface-2 fill, `--border-strong` outline, 600 weight; on hover a blue
  border and light-blue text.
- **Social icons:** muted gray at rest, blue on hover.
- **Cards:** `--entry` fill and `--border` edge; the edge turns dark blue on hover.
- **Tags:** pills (tint fill, edge and text) in the matching accent style's color: a tag named like a
  style (`hugo`) uses it automatically, others are mapped in the `tags` list in
  `data/accents.yaml`, and unmatched tags stay green. Brighter on hover. Write tags in front matter
  the way they should display (`tags = ['GitHub Actions', 'AI', 'libFuzzer']`); Hugo still makes
  lowercase URLs (`/tags/github-actions/`), and the color mapping uses those slugs. Names show
  exactly as written (`capitalizeListTitles = false` in `hugo.toml`). The exception is a name
  that doesn't belong in a URL: C++ and AFL++ are written as `cpp` and `aflplusplus` (their
  accent styles' names, so the color matches by itself) and get their display name from
  `content/tags/<name>/_index.md`. A tool gets a tag when a post or project is really about it,
  and a new tool tag gets its own accent style. Projects have tags too. Posts show them at
  the top (under the date line, slightly smaller) and at the bottom, and every card in a post list
  shows its post's tags, all through `layouts/_partials/post_tags.html`.
- **Code blocks:** Hugo's `github-dark` highlighting on `#111318` with a `--border` edge; long
  lines scroll instead of wrapping mid-token. Comments are the lowest-contrast token at 6:1 (AA).
- **Inline code:** surface-2 fill, thin border, 4px radius.
- **Blockquotes:** 3px green bar, upright body text.
- **Tables:** horizontal rules only, surface-2 header row, scroll sideways on phones.
- **Images:** 1px `--border` so dark screenshots don't blend into the page.
- **Title numbers:** posts are numbered by project: "#2.3" is part 3 of project #2. Projects
  have a number set by hand (`number = 2` in front matter); a post's number is worked out from
  its `project` and its place in that project's reading order (by date, drafts excluded, the
  same order as the part line and the project box), so posts never carry a `number` and two
  can't collide. A post with no project gets no number. Shown in green in front of the title: on
  the page's own heading, on its card in every list, and in the project box's label
  (`layouts/_partials/title_number.html`, computed in `layouts/_partials/page_number.html`).
  Green and tabular like the section numbers, because it's an ordinal label, not part of the
  name; "#" keeps it from reading as a section number. The build fails if two projects share a
  number. Backdating a post into the middle of a project shifts the parts after it, so new posts
  go at the end. Numbers aren't in URLs, browser tab titles or link previews' titles; social
  cards show them as the small green label ("NO. 2.3", "PROJECT NO. 2").
- **Part line:** a post that belongs to a project shows "Part 3 of 8 in the project <name>"
  under its tags, in muted text with the project name as a link (`layouts/single.html`). Parts
  follow the posts' dates, the same order as the project box, and drafts don't count.
- **Pagination:** a list longer than one page (`[pagination] pagerSize` in `hugo.toml`, 10) ends
  with the blue Prev and Next buttons and "Page 2 of 3" in muted text centered between them
  (`layouts/_partials/page_nav.html`), on the Blog and tag pages and
  the Projects page. One page of entries shows nothing.
- **Numbered sections (posts only):** each `##` section heading is numbered "1.", "2.", ... with
  the number in green, and the table of contents shows the same numbers. It's generated with CSS
  counters, so headings are written plainly in Markdown, never numbered by hand. Pages (About,
  Resume) aren't numbered; any page can override with `numberHeadings = true` or `false` in front
  matter. `###` subsections stay unnumbered.

## Print

Printing a page (or "Save as PDF") uses a light version of the site from
[`assets/css/extended/zz-print.css`](assets/css/extended/zz-print.css). Browsers drop background
colors when printing, so without it the screen palette prints as light gray text on white paper.

- **Colors:** the tokens switch to a light palette, and every text color is 7:1 or better on white.
  Accents print as plain text (their own rule in `accents.css`).
- **No site chrome:** the header, footer, breadcrumbs, table of contents, tags, project box, post
  navigation, copy buttons and "View source" link are hidden.
- **Links** print as plain text followed by their destination in parentheses, like
  "GitHub (https://github.com/ErikFailing)". Same-page and email links skip it, and site-relative
  links get `erikfailing.com` in front.
- **Code** prints black with gray comments, and long lines wrap instead of being cut off at the
  page edge. Tables print full width.
- **Type:** body 11pt; headings use fixed sizes instead of the screen's fluid scale.
- **Checking it:** Ctrl+P in Chrome, or
  `chrome --headless --print-to-pdf=out.pdf <url>` against `hugo server`.

## Social cards

Every page gets a 1200×630 preview image for shared links (LinkedIn, Slack, Discord, X), drawn at
build time by [`layouts/_partials/social_card.html`](layouts/_partials/social_card.html) and
published next to the page as `social-card.png`. Nothing to do per post: the card picks up the
title and post number on its own.

- **Layout:** the canvas with a blue-to-green strip (logo colors) along the top; the EF monogram, my name
  (`--primary`, bold) and "Software Security Engineer" (`--secondary`) at the top left; the post
  number ("NO. 3") or "TAG" as a green label; the page title large in `--primary` bold; the
  domain in `--secondary` at the bottom. Titles over 36 characters shrink a step and over 60 shrink
  again, so they stay within three lines. The home page shows `params.tagline` from `hugo.toml`
  instead of a title.
- **Files:** the background is [`assets/img/social-card-base.png`](assets/img/social-card-base.png)
  (strip and monogram only; all text is drawn by Hugo). The fonts are static Regular and Bold
  instances of the site's Open Sans in `assets/fonts/`, made from
  `static/fonts/open-sans-latin-wght-normal.woff2` with fontTools' `instantiateVariableFont`
  (`wght` 400 and 700, saved uncompressed as TTF), because Hugo's text drawing can't read WOFF2 or
  variable fonts. They're build inputs only and aren't published.
- **Overriding:** a page with its own image (`images = ['...']` in front matter, or a page resource
  named `*feature*`, `*cover*` or `*thumbnail*`) uses that instead, through
  `layouts/_partials/templates/_funcs/get-page-images.html`.
- **Checking:** LinkedIn caches previews; after changing a published card, refresh it with the
  [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/).

## Accents

Color draws the reader to the important points, a nod to the colored keywords in text games like
Caves of Qud. Accents are written by hand (by me or an LLM) in the Markdown, so they go exactly on
the words that matter.

**Syntax:** `{=style: text=}`. It works on a word, a phrase or a whole sentence (even across a
line break), bold or `code` inside still works, and GitHub's file view shows it as plain text:

```markdown
The {=flow: upload step=} {=glitch: skips anything starting with a dot=} by default.
{=point: If the build fails, nothing deploys=}, so the live site stays on the last good version.
```

**Two tiers:**

1. **Key point (`{=point: ...=}`):** the one takeaway of a section, the phrase a skimming reader
   must not miss. Shown in true italic, in the brightest text color, at a medium weight (560,
   below the colored accents' 600). Italic is the conventional mark for stress, and it's the one
   signal nothing else on the site uses. **At most one per section**, and not every section needs one.
2. **Colored accents (every other style):** a tool, company, person, place or idea that carries
   a paragraph, in a color from the palette below.

**How to accent a page:**

- **About one accent per paragraph, on average.** Some paragraphs get two, some get none; skip a
  paragraph when nothing in it is worth pulling out.
- **Accent the main idea.** Skimming only the colored text should give the gist of the page.
  Accent the phrase that carries the point ("never lands on the live site by surprise"), not just
  any noun that happens to be in the palette.
- **Keep accents short:** usually 1 to 6 words, and key points around 10 words at most. Highlight
  the core of the idea, not the whole sentence or bullet ("so {=point: the live site stays on the
  last good version=}", not the full bullet); long key points lose their punch.
- **Save plain `*italics*` for titles, defined terms and single stressed words,** so they don't
  compete with key points.
- **Picking a style:** a named tool, language, company, person or place gets its own style
  (`python`, `docker`, `boeing`, `rocket`). Otherwise pick the vibe that matches what the phrase
  is about (attack, defense, danger, winning, flow, secrets...). The palette's `use` notes list
  which style fits which tools and terms.
- **Be consistent:** a tool gets the same style every time it's accented.
- **Never** in headings, links, code or tables. The resume gets no accents; About gets them
  sparingly.

**The palette** lives in [`data/accents.yaml`](data/accents.yaml): every style's colors and a
`use` note saying when to pick it, including suggested styles for tools and terms. The CSS is
generated from it, and a misspelled style name fails the build. In short:

| Style | Look | Use for |
|---|---|---|
| `point` | bright italic, medium weight | The key point of a section (tier 1) |
| `crimson` | red | Attacks and offensive work: pentesting, red teaming, phishing, takeovers, attack surface |
| `blaze` | red → orange gradient | Something on fire: RCE, exploit development |
| `glitch` | magenta → red gradient | Unknown, corrupted or absurd: zero-days, memory corruption, surprising gotchas |
| `toxic` | lime → purple gradient | Injection bugs: SQL injection, command injection, XSS |
| `ascend` | orange | Climbing up or breaking out: privilege escalation, sandbox escapes |
| `flood` | sky blue | Overflows: buffer and integer overflows |
| `ghostly` | pale lavender → violet gradient | Haunted or invisible: use-after-free, clickjacking, CSRF, side channels |
| `static` | cyan → magenta gradient | Noise and chaos: fuzzing in general, CmpLog, race conditions, visual glitches |
| `arcane` | violet | Secrets, deep knowledge, AI: reverse engineering, crypto, hashes, SRI, LLMs |
| `trophy` | gold | Winning and proving it: CTFs, PoCs, bug bounties, awards, scores |
| `ward` | green | Defenses: defense in depth, least privilege, threat modeling, CSP, HSTS, DNSSEC, SPF/DMARC, MFA |
| `iron` | steel gray-blue | Machinery: supply chain, SBOMs, plumbing, black-and-white brands (Unreal, Unity, Squarespace) |
| `flow` | cyan | Pipelines: CI/CD, GitHub Actions/Pages, Dependabot, build and deploy steps |
| `clarity` | pale gold | Legibility: WCAG, accessibility, readability, fonts |
| `signature` | blue → violet gradient | Me (Erik Failing) |
| `rocket` | gold → red gradient | Huntsville, Alabama (the Rocket City) |
| `anchor`, `qud` | own gradients | World Anchor, Caves of Qud |
| Brand styles | brand colors | Companies (`boeing`, `northrop`), AI (`claude`, `openai`), languages (`python`, `rust`, `golang`, `javascript`, `typescript`, `cpp`, `csharp`, `dotnet`, `java`, `bash`, `powershell`, `zig`), security tools (`ghidra`, `burp`, `wireshark`, `metasploit`, `kali`, `htb`, `tryhackme`, `splunk`), fuzzing and analysis tools (`aflplusplus`, `libfuzzer`, `sanitizers`, `protobuf`, `casr`; picked hues, since most have no brand color), dev tools (`git`, `docker`, `kubernetes`, `terraform`, `ansible`, `aws`, `azure`, `cloudflare`, `linux`, `hugo`, `vscode`, `vim`, `godot`, `steam`, `letsencrypt`) |

**Adding a style:** add it to `data/accents.yaml` with one color (solid) or two (gradient) and a
`use` note. Keep the palette mostly solid; gradients are for signature styles only (about 1 in 5).
Brand colors use the brand's own color, lightened (keeping the hue) if needed to pass 7:1.

**How it's built:**

- `{=` and `=}` are Goldmark passthrough delimiters (`hugo.toml`), so Markdown hands the text
  untouched to [`layouts/_markup/render-passthrough.html`](layouts/_markup/render-passthrough.html),
  which renders it as inline Markdown inside `<span class="accent accent-STYLE">`. Code spans are
  never touched. A malformed accent or unknown style fails the build, and
  [`layouts/_markup/render-link.html`](layouts/_markup/render-link.html) fails it on the old
  `[text](=style)` syntax (otherwise it renders links exactly like Hugo's default).
- Each style's class is generated from the data file
  ([`assets/css/accent-styles.css`](assets/css/accent-styles.css)); shared rules, the key-point
  look, gradients and print/high-contrast fallbacks are in
  [`assets/css/extended/accents.css`](assets/css/extended/accents.css).
- A gradient is painted inside the letters of one element (`background-clip: text`), so screen
  readers and copy/paste see normal text.
- Every color and every point along each gradient passes 7:1 on the canvas. Solid blues are fine:
  links are always underlined and accents never are.

## Project themes

Each project, and everything that belongs to it, gets a slight theme in one color of its own, so a
reader can tell the projects apart at a glance. It's four pieces, always together:

1. **A glow:** a soft light in the project color, with a fainter second light drifted a little in hue
   (where the browser supports relative colors; otherwise the same color).
2. **A pattern:** a faint background pattern in the project color, fading out before the body text.
3. **Numbers:** the title number ("#3.2") and the section and table-of-contents numbers use the project
   color instead of green.
4. **The header bar:** the bar behind the name and the menu takes a whisper of the project color (8% over
   the canvas), with a hairline edge in it (38%). Everywhere else the bar is the canvas color with a
   neutral hairline. Either way it's solid, so the glow and the pattern start below it and never run
   behind the header's text.

**Where it shows, and how strong:**

- **Cards, balanced:** every card for a post or project in a themed project (the Projects page, the
  Blog page, tag pages) gets the glow from its top-left corner, a fainter one from the bottom-right,
  the pattern fading out from the corner, and a project-colored title number.
- **Full pages, stronger:** a project's own page and every post in it get the glow and pattern at the
  top of the page, about 760px deep, plus all the numbers and the tinted header bar.
- **Nowhere else.** List pages, About, the resume and posts outside a project are unchanged. Print is
  unchanged too: the rules are screen-only.

**Setting it up:** a project picks its theme in its own front matter, and its posts follow through
their `project` field:

```toml
accent = 'crimson'      # a style from data/accents.yaml; its (first) color is the project color
pattern = 'crosshatch'  # grid, dots, crosshatch or none
```

A project with no `accent` gets no theme. An unknown style or pattern fails the build.

| Project | Accent | Color | Pattern |
|---|---|---|---|
| #1 This Site | `arcane` | violet `#b69cff` | grid (a blueprint) |
| #2 GameNetworkingSockets | `flow` | cyan `#4fd8e0` | dots (static) |
| #3 Web bug bounty | `crimson` | red `#ff6b6b` | crosshatch |

**Rules:**

- **Never a blue project color.** Blue means "you can act here", and a blue section number would read
  as a link. Pick a style whose color is clearly not the link blue.
- **One color per project, from the palette.** Every accent color already passes 7:1 on the canvas, so
  the recolored numbers do too.
- **Body text never changes color,** and the pattern fades out near the top of the article, so most
  reading happens on the plain canvas.

**How it's built:** [`layouts/_partials/project_theme.html`](layouts/_partials/project_theme.html)
works out a page's or card's project. Posts and project pages carry `data-project-page="<slug>"` on
their article, and cards carry `data-project="<slug>"`.
[`assets/css/project-themes.css`](assets/css/project-themes.css) is a template run at build time (like
the accent styles): it writes each project's color and pattern as custom properties, then the shared
rules. The full-page rules select `body:has([data-project-page])`, so a browser without `:has()`
simply shows the page unthemed. There are no inline styles, so the Content-Security-Policy is
unchanged.

## Writing for skimmers

Open each post with a one-to-three-sentence summary, use a descriptive h2 every few hundred words,
keep paragraphs short, and use descriptive link text ("the AFL++ docs", not "here").

## Changing the theme

- Edit tokens in the first block of `theme.css`; components reference the tokens, so most changes
  are one line.
- Check any new text color reaches 7:1 (body) or 4.5:1 (minimum) against `#08090c` and the
  surfaces, e.g. with the [WebAIM contrast checker](https://webaim.org/resources/contrastchecker/).
- Save CSS files as UTF-8 **without** a byte-order mark.
- To bring back a light mode, set `disableThemeToggle = false` in `hugo.toml`, move the dark
  values to `:root[data-theme="dark"]` only, and add a light palette on `:root` with darker
  accents (for example blue `#0b62b8`, green `#0f7040` on white); the current accents fail on
  white.
