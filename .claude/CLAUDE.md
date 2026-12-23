# Portfolio site

Karan Kumar's UX portfolio, live at https://karanqmr.com. The main readers are recruiters and hiring managers, who skim first and read closely second.

It is plain HTML, CSS and JavaScript on GitHub Pages, with no build step and nothing to install. Whatever lands on `main` goes live.

## Writing

- The voice is warm, a little playful, and in the first person.
- No em-dashes anywhere. Recast the sentence instead. En-dashes are only for number ranges.
- Write the way Karan talks. Avoid the patterns that make copy sound machine-made: "X, not Y" contrasts, slogans, stacked fragments, announced honesty ("stated plainly"), "lesson" boxes, and large pull quotes nobody said.
- Every number, quote and finding has to come from the project itself. If one is missing, ask Karan or leave it out.
- ElderMotion and AI Study Buddy are concept projects: designed and evaluated, never released. Write "final prototype" or "the version we designed", not "shipped" or "launched".
- Keep the limitation statements and the "My contribution" notes when you edit or trim a case study. They tell a reader what Karan did personally and how far each claim goes.
- Show cuts to case-study text as a diff and wait for a yes before you commit them.

## Design

The visual system is settled. Build with the colors, fonts, shadows and components already in `css/style.css`, and ask before you add a new one.

- Fonts are Bricolage Grotesque for headings, Inter for text, and the system monospace for small labels in the case studies.
- The accent is `#ce6346`. On the light backgrounds its contrast is under 4:1, so small accent-colored text needs a darker shade, such as the `#a34729` used for `.about-eyebrow`. Text on top of the accent is dark (`#1c1a17`), not white.
- These also stay as they are unless Karan asks:
  - the project order: ElderMotion, AI Study Buddy, Aeries
  - the shorter, collapsed format of the Aeries page
  - case studies that work both as a quick skim and as a full read
  - the "type toy" on the home page (the shape that cycles through words)
  - the Aeries and Quickbase names and branding
- A first visit opens in light mode. After that, the site remembers the visitor's choice.
- Boxes are for things a reader should stop at: My contribution, How might we, the scope and limitation notes, and parts inside a diagram. On the About page, the Spotify and Letterboxd cards keep theirs too. Everything else sits open on the page.
- The movements are settled: project covers grow into their pages, pins and notes link up on the ElderMotion Community screen, step numbers change shape, and project images spring one corner on hover. Ask before you add another one. Scroll-in animations were removed on purpose.
- Animations need a `prefers-reduced-motion` version.

## Things that break easily

- **Dark mode on case studies.** Those pages use inline styles, and `css/style.css` maps each inline color to a dark one ("dark-mode override map"). A color that isn't in the map stays light in dark mode, so reuse a mapped color or add yours to the map.
- **Cached files.** Pages load CSS and JS with a version, like `style.css?v=28`. When you change one of those files, raise its number on every page that loads it, or returning visitors keep the old copy.
- **Image sizes.** Keep `width` and `height` on every content `<img>`, and keep the global `img{ height:auto; }` rule. Without that rule, images stretch to full height on phones.
- **Large images.** Web versions live in `assets/slots/` as `.webp`. Give big ones a smaller copy, named by width like `ae-cover-700.webp`, and load it with `srcset` and `sizes`.
- **Shared page code.** There are no templates, so the nav, footer, theme script and analytics tag are repeated in all five pages and in `404.html`. Change them in all six. `404.html` can load at any address, so its links and files start with `/`.
- **Link previews.** Each page has its own `og:` tags and an image in `assets/social/` (1200x630 `.jpg`, because some apps can't show `.webp`). Update them when a title or cover changes.

## Automatic updates

A scheduled GitHub Action commits fresh Spotify, Letterboxd and photo data to `main` several times a day, so `main` moves even when nobody is working on it. `scripts/README.md` explains the setup.

- Don't edit `data/now.json`, `data/wander.json`, `data/genre-cache.json` or `assets/wander/` by hand, because the Action manages them. `data/favorites.json` and `data/wander.config.json` are the ones to edit.
- Merge `origin/main` into your branch before you push. If those generated files conflict, take the version from `main`. If git refuses because of "unrelated histories", the clone is shallow: run `git fetch --unshallow origin` and merge again.

## Before and after a change

Start by giving Karan one full list of the changes you want to make. Then put everything Karan approves into a single pull request and merge, not one for each change.

1. Run `node scripts/lint-content.mjs`. It checks the pages for em-dashes, "shipped" claims and missing alt text, and it also runs on every pull request.
2. Serve the folder locally (`python3 -m http.server`) and look at the changed pages at phone and desktop width, in light and dark mode. The About page cards load data, so they don't fill in when you open the file directly.
3. Open a pull request only when Karan asks for one. Squash-merge it, and don't force-push.
4. After a merge, check that the change is live on https://karanqmr.com and looks right at phone width.

`TODO(karan)` comments mark wording or layout that Karan still has to confirm. Leave them in place until Karan answers.
