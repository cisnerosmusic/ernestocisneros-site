# Ernesto Cisneros Cino

**Composer, Pianist, Digital Artist, Mathematician & Writer**

Personal website of Ernesto Cisneros Cino, a Cuban composer, pianist, digital artist, and writer based in Miami. This site serves as the central hub for his music, digital art (NFTs), published writings, theoretical research, and social impact projects.

Live at **[ernestocisneros.art](https://ernestocisneros.art)** | ~350 pages across 7 full languages (EN, ES, FR, IT, RU, JA, KO) + NFT Backup Guide in 14 languages

---

## Sections

- **Music**: Eight album pages with integrated web players: *Atlas of Fragmented Light*, *Glacial Paths*, *Mare Incognitum* (3D WebGL visualization), *Nocturne of Glass Currents*, *Sandbank*, *Trash*, *Velvet Alloy*, and *Other Musical Works*. Full cross-navigation between all albums. FR, IT, JA, KO, and RU carry four full album pages each and redirect stubs for the other four; ES has two stubs (22 in total).
- **NFT**: Selected works on Ethereum, Tezos, and Bitcoin. Collected works, BTC Ordinal Inscription #95908, community portraits (The Ernestitos), marketplace links, and Resources subpage with the Foundation backup guide, wallet guide, smart contracts guide, and decentralized storage guide.
- **Books**: *Sombras, Datos y Relampagos*, *La Sospecha Razonable*, *No apagues la luz* (horror, 11 stories + prologue, full bilingual web edition: 13 EN chapters + 13 ES chapters), *Huella*, *La Necesidad de Creer*, and *Manual de bolsillo para sonidistas* (technical sound engineering reference, 40pp, Spanish only). All 6 books now have individual pages in all 7 languages (EN, ES, FR, IT, RU, JA, KO = 42 book subpages). JA pages feature cultural localization connecting to Japanese literary traditions; KO pages feature cultural localization connecting to Korean cultural traditions (한, 민중미술, K-horror, 직지, 무속, 판소리). Available on [Amazon](https://www.amazon.com/stores/Ernesto-Cisneros-Cino/author/B0FP5KBFNN), Zenodo (open access), and via Stripe (PDF).
- **Ideas**: 16 essays and research pieces across four domains: art & poetics, cosmology & physics, culture & exile, and technology & society. Includes independent research in stochastic cosmology ([ORCID](https://orcid.org/0009-0002-2833-1787)). Featured essays: *Cuba: el riesgo de repetir el mecanismo* (ES/EN) with downloadable PDFs, *The Invisible Power of Algorithms* (EN/ES). The Spanish index also links to the [Atlas Comparado de las Culturas](https://concordancia.ernestocisneros.art/), an open research project under construction.
- **Published Elsewhere** (`ideas/published-elsewhere.html`, 7 languages): essays and poems in external media, press interviews, and an archive of external references in three sections: press, concerts and radio (`#press`), digital art and Web3 (`#crypto`), and film catalogues and awards (`#film`). It links to the original sources and hosts no third-party material. Cross-linked with the interviews on *Other Musical Works* (`#interviews`).
- **Impulses.art**: Therapeutic music for refugees, families, and vulnerable communities. [impulses.online](https://impulses.online)
- **Biography**: Background and trajectory. Links to Wikipedia, IMDb, ORCID.
- **Contact**: Collaborations, commissions, and conversations. Features the animated "Linterna" beam-edge effect, a gold conic-gradient light that traces the contact block border on scroll, adapted from the Index01 effects library.
- **Privacy Policy**: Cookie-free analytics disclosure, data handling, and GDPR/CCPA compliance.
- **NFT Backup Guide**: Step-by-step guide to back up NFTs from Foundation marketplace before shutdown. Available in 14 languages with full SEO, hreflang, and Schema.org structured data.
- **NFT Resource Guides** (EN + ES): Wallet guide, smart contracts guide, and decentralized storage guide for artists navigating Web3.

## Multilingual

Full site available in **7 languages**:

- English (EN): Root domain
- Spanish (ES): `/es/`
- French (FR): `/fr/`
- Italian (IT): `/it/`
- Russian (RU): `/ru/`
- Japanese (JA): `/ja/`
- Korean (KO): `/ko/`

**NFT Backup Guide** available in **14 languages** (7 above + 7 additional):

- Chinese (CH): `/translations/ch/`
- Portuguese (PT): `/translations/pt/`
- Ukrainian (UC): `/translations/ucr/`
- German (DE): `/translations/de/`
- Arabic (AR): `/translations/arabe/` (RTL)
- Farsi (FA): `/translations/far/` (RTL)
- Hindi (HI): `/translations/hindi/`

Automatic language detection via `lang-detect.js` with manual switcher in navigation and footer. hreflang links on all pages for proper language negotiation. The backup guide includes a 14-language switcher in each page header.

## Tech Stack

Static site built with vanilla HTML, CSS, and JavaScript. No frameworks, no build step.

- **Fonts**: Cinzel (display), Cormorant Garamond (body), Space Mono (mono) via Google Fonts; Noto Serif JP for Japanese, Noto Serif KR for Korean
- **Korean typography**: `word-break: keep-all`, `line-break: strict`, Noto Serif KR
- **Japanese typography**: kinsoku shori (禁則処理), `line-break: strict`, Noto Serif JP
- **Design**: Dark theme (`#080604`) with gold accents (`#d4a030`), particle canvas animations, responsive layouts
- **Audio**: Custom HTML5 audio players per album with track-by-track playback
- **3D**: Three.js WebGL visualization on Mare Incognitum album page
- **Video**: Compressed MP4 (H.264) with autoplay/loop for NFT pieces
- **Effects**: CSS `@property`-powered animated effects from the Index01 effects library; beam-edge "Linterna" (conic-gradient rotating border light with `mask-composite: exclude`, triggered by `IntersectionObserver`), adapted to site gold palette
- **Web app manifest**: `manifest.json` with 192px and 512px icons (installable; no offline service worker)
- **Payments**: Stripe Payment Links for book sales (EN/ES), integrated into Books section
- **Analytics**: GoatCounter (cookie-free, privacy-respecting) on all public pages. [Dashboard](https://ernestocisnerosart.goatcounter.com)
- **Social**: Linktree in footer across all pages, IMDb on biography

## SEO / GEO Infrastructure

The site uses an external JSON-LD schema architecture for search engine and generative AI optimization:

- **37 schema files** in `assets/schemas/` (Person, Book, MusicAlbum, Article, VisualArtwork, Project, etc.) with enhanced JSON-LD Book schema including BreadcrumbList
- **`ideas-published-elsewhere.json`**: `ItemList` of the 29 external references, newest first. The global Person schema points to it through `subjectOf`
- **`schema-loader.js` (v2.0.0)**: Fetches and injects schemas at runtime via `data-schema` attributes with language detection
- **`footer-lang.js`**: Manages multilingual language switching in the footer
- **`llms.txt`**: LLM discovery file following the emerging 2026 standard, including a Press and Credits section
- **`AGENTS.md`**: Protection instructions for AI agents working on this repository
- **Pre-commit hook** (`.githooks/pre-commit`): Blocks accidental deletion of schemas, analytics, or agent instructions
- **hreflang + canonical** on all ~350 pages (7 languages + x-default, 14 languages for backup guide; redirect stubs excluded), complete hreflang reciprocity across all 7 languages including 42 book subpages
- **`sitemap.xml`** with 330 URLs covering all languages and translations
- **OG/Twitter tags** on all pages including redirect stubs for consistent social sharing
- **Accessibility**: `aria-label` on all logo links, semantic heading hierarchy (h1→h2→h3, no skips), `defer` on all scripts, `prefers-reduced-motion` respected on animated effects
- **`robots.txt`** with explicit permissions for AI crawlers (GPTBot, anthropic-ai, Claude-Web, Google-Extended, DeepSeekBot, Gemini, YouBot, Diffbot, and others)

## Project Structure

```
index.html                Home
biography.html            Biography (Wikipedia, IMDb, ORCID)
books.html                Published books (Amazon + Stripe)
contact.html              Contact (beam-edge "Linterna" effect)
ideas.html                Essays index
ideas/                    17 pages: essays, topic indexes, and Published Elsewhere
impulses-art.html         Therapeutic music project
music.html                Music index
music/                    8 album pages with integrated players
nft.html                  NFT selected works
nft/                      7 collection pages (ETH, Tezos, BTC, gifts, marketplaces, resources, learn)
books/                    "Don't Turn Off the Light" web edition (13 EN chapters)
guide-backup-nft-en.html  NFT Backup Guide (English)
guide-wallet-en.html      NFT Wallet Guide (English)
guide-smart-contracts-en.html  Smart Contracts Guide (English)
guide-where-your-art-lives-en.html  Decentralized Storage Guide (English)
particles.html            Particle canvas visualization
es/                       Spanish (full mirror + 4 guides + 13 book chapters + 15 essays)
fr/                       French (full mirror + 8 music redirects)
it/                       Italian (full mirror + 8 music redirects)
ru/                       Russian (full mirror + 8 music redirects)
ja/                       Japanese (full mirror + 8 music redirects)
ko/                       Korean (full mirror + 8 music redirects)
translations/
  arabe/                  Arabic guide (RTL)
  ch/                     Chinese guide
  de/                     German guide
  far/                    Farsi guide (RTL)
  hindi/                  Hindi guide
  pt/                     Portuguese guide
  ucr/                    Ukrainian guide
assets/
  audio/                  Audio files (6 album directories + individual tracks)
  css/                    3 stylesheets (fonts.css, main.css, nav.css)
  images/                 23 images (portraits, logos, book covers)
  js/                     7 scripts (nav, lang-detect, schema-loader v2, footer-lang, components, crypto-tracker, main)
  nft/compressed/         35 optimized images and videos for NFT sections
  pdf/                    PDFs: 8 cosmology papers, 6 technology papers, 5 essay PDFs
  schemas/                37 JSON-LD structured data files
components/               Reusable header (2.9KB) and footer (7.9KB) HTML
manifest.json             PWA manifest with app icons
llms.txt                  LLM discovery file
humans.txt                humans.txt (humanstxt.org format)
AGENTS.md                 AI agent protection instructions
.githooks/pre-commit      Schema/analytics protection hook
scripts/validate.py       Site integrity validator (also runs in CI)
robots.txt                Search engine + AI crawler directives
sitemap.xml               Full multilingual sitemap (330 URLs)
privacy-policy/           Privacy policy
404.html                  Custom error page
```

## Updating External References

When adding an entry to Published Elsewhere:

1. Check the link, date, and credit at the source; prefer the original over copies, and label copies as such.
2. Add it to the page in all 7 languages.
3. Add it to `assets/schemas/ideas-published-elsewhere.json`, keeping date order, `position`, and `numberOfItems` in step.
4. Update `lastmod` in `sitemap.xml`, and `llms.txt` if the entry is significant.
5. Run `python scripts/validate.py`.

## Agent Protection

This repository includes a multi-layer defense system to prevent AI agents from accidentally deleting critical infrastructure:

1. **External schemas**: JSON-LD lives in separate `.json` files, not inline in HTML
2. **AGENTS.md**: Read-first instructions for any AI agent working on the code
3. **Pre-commit hook**: Blocks commits that remove schemas, GoatCounter, or AGENTS.md
4. **HTML comments**: `<!-- CRITICAL SEO/GEO -->` markers on protected elements
5. **Multilingual safeguards**: Changes to pages require updates across all 7 language versions

The site contains ~350 pages across 7 full languages + 7 additional translation languages. Always verify that schema, hreflang, and analytics changes are propagated to all language versions.

To activate the pre-commit hook after cloning:

```bash
git config core.hooksPath .githooks
```

## Deployment

Static site on GitHub Pages with custom domain. To serve locally:

```bash
python3 -m http.server 8000
# or
npx serve .
```

## License

All rights reserved. See [LICENSE](LICENSE) for details.

---

**[ernestocisneros.art](https://ernestocisneros.art)**

*Last updated: December 28, 2026*

---

Developed by [Index01](https://index01.net)
