# Personal Academic Homepage

A bilingual academic homepage for Yangtian Ye (叶阳天).

Live site: https://yyt-66.github.io/

## Edit content

Edit `content.js` to update names, affiliation, biography, portrait, research interests, email, WeChat, CV, social profiles, news, affiliations, research entries, and notes. Text objects use `en` and `zh` keys. Use paths relative to this repository root for local files, such as `assets/about/portrait/portrait.jpeg` or `assets/contact/cv/cv.pdf`.

Group files by section and entry under `assets/`. A news entry keeps the certificate and optional `trophyImage` in `photo/` and publisher logos in `media/`. Keep shared university marks in `assets/affiliations/shared/` and paper covers under `assets/research/<group>/<work>/cover/`.

In `bio.en` and `bio.zh`, separate paragraphs with blank lines (`\n\n` in ordinary quoted JavaScript strings), and wrap bold text in `**double asterisks**`. Bold text and links such as `[**display text**](https://example.com/)` are supported. Links accept only HTTP/HTTPS addresses; arbitrary HTML and other Markdown formatting are not supported. Set `affiliationUrl` to link the institution below the name.

The `interests` array controls the four first-screen research labels: `Embodied AI`, `Multimodal Perception`, `Robot Reasoning & Planning`, and `Foundation Models`. These display labels are separate from the research filter tags below.

Set `email` to the public email address and `wechat` to the WeChat ID. The Email entry opens a mail link. In the hero, clicking the WeChat chip copies the ID; in the contact section, Email and WeChat share an icon, account, and separate Copy button layout.

Research groups: `representative`, `projects`, `others`. Research tags: `perception`, `understanding`, `planning`, `models`, `sensors`, `teleoperation`, `imitation-learning`, `haptics`, `world-model`. The Research filters use these same IDs; categories without entries show an empty state. The three hero cards only navigate to the Research section; they never change the selected filter. On mobile, research topics form a horizontally scrollable row with touch-friendly buttons, and all research groups use a single-column card feed. Replace sample outlines with verified work and set `placeholder: false`. Missing information is intentionally marked as pending.

News entries accept `date`, bilingual `text`, and an optional `url` for the whole news text. They can also include `image`, bilingual `imageAlt`, and `imageWidth` / `imageHeight` (the actual image dimensions). Images display at a larger size without cropping, with no link or view button. Omit `image` for a text-only update.

Add new updates to the beginning of the `news` array, with the latest first. The compact News panel scrolls vertically when its contents exceed its maximum height. It supports mouse, touch, and keyboard scrolling. Publisher logos display at a consistent 22 px height with their original proportions, and each badge adapts to the logo width; use an official dark/colored logo when displaying it on a light badge.

To add publisher badges below a news item, use `mediaLinks: [{ label: { en: 'Publisher', zh: '媒体名称' }, url: 'https://example.com/article', logo: 'assets/news/2026-09-maker-china/media/publisher.png' }]`. Omit `logo` to show a text badge, or add `theme: 'dark'` for white logos that need a dark background. Empty URLs are hidden. Both News and Research preserve their configured order and use plain text, not Markdown. Use the News `url` or `mediaLinks` and Research `links` fields for links. Official logo sources are recorded in `assets/news/2026-09-maker-china/media/SOURCES.md`.

Affiliations are listed in their configured order, with the latest start date first. Each entry accepts bilingual `period`, `role`, `organization`, optional `department` and `programme`, and a short `detail`; use `logo` for a local institution logo and `url` for its official website. `detail` supports the same safe bold/link formatting as the biography. Official logo sources are recorded in `assets/affiliations/SOURCES.md`.

The affiliations carousel centers one card and exposes neighboring cards on both sides. Moving the mouse onto an exposed card selects it after a brief hover; keeping the mouse still does not repeatedly advance the carousel. Clicking a card, using the arrow buttons, or pressing the left/right arrow keys also selects a card, with navigation looping at either end. Touch input selects cards by tapping. Dates appear first at the top left of each card. Institution logos have transparent backgrounds; set `logoTheme: 'monochrome'` to render an existing white transparent logo in black. The home and notes footers display the site's copyright under `yeyangtian`.

The `notes/` directory contains the bilingual notes index. An article URL must point to an existing external article or a local HTML file; article bodies are not generated automatically.

Small interface text uses the shared `--font-min: 12px` token in `styles.css` across desktop and mobile layouts. Chinese and English section headings omit trailing full stops. Design references are recorded in `ATTRIBUTION.md`.

## Preview locally

```sh
python3 -m http.server 4173
```

Open http://localhost:4173/. No dependencies or build step are required.

## Publishing

GitHub Pages publishes `main` from the repository root. Push an update to `main` to deploy. The `.nojekyll` file disables Jekyll processing for this static site.

Both HTML pages currently use `noindex, nofollow` because the personal details and publications are placeholders. Once real content is complete, update this setting in both pages if search engine indexing is desired.

See [ATTRIBUTION.md](ATTRIBUTION.md) for design references.
