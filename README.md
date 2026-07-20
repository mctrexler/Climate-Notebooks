# Climate Notebooks — static site

Plain HTML/CSS, ready to deploy to Netlify.

## Deploy
1. Drag this whole folder (or a zip of it) onto https://app.netlify.com/drop, or connect it as a Git repo in Netlify and set publish directory to `/`.
2. Point your `climatenotebooks.net` DNS at the new Netlify site once you're happy with it.
3. `netlify.toml` includes 301 redirects from the old Hostinger URL paths (e.g. `/climate-intelligence-business-packs`) to the new `.html` filenames, so existing links/bookmarks/SEO don't break.

## Structure
- `index.html` — Home
- `business-packs.html` — Business Intelligence subscription
- `downloadable-packs.html` — one-time-purchase Notebooks
- `library-packs.html` — Climate Library subscription ($9.99/mo)
- `about.html` — Team bios + contact
- `terms.html`, `privacy.html` — legal placeholders (see below)
- `css/styles.css` — shared design system

## Still needs your input before launch
- **Terms & Conditions / Privacy Policy**: I didn't have the original legal copy to carry over cleanly, so these are marked as placeholders. Drop your real text into `terms.html` and `privacy.html`.
- **Contact forms**: per your instruction, all "contact us" actions are `mailto:info@climatographer.com` links rather than a hosted form. If you'd rather use Netlify Forms later, that's a small addition (add `data-netlify="true"` to a `<form>` and a hidden `form-name` input).
- **Images**: currently hotlinked from the old Hostinger/Zyro CDN (`assets.zyrosite.com`). Cloudflare Image Resizing params in those URLs are tied to that CDN's own zone and behave inconsistently from a different domain, which is almost certainly why sizing looks off on Netlify. Once you send over the actual image files, I'll self-host them in `images/` (already scaffolded) with consistent, locally-controlled sizing.

## Recent updates (this pass)
- Renamed throughout: "NotebookLM" → **Gemini Notebook**, per Google's July 16, 2026 rebrand (same product, same links, new name).
- Renamed "Business Intelligence" → **Business Suite**, now priced at **$99/month**, including the full Climate Library and discounted $200/hour advisory access.
- Climate Library stays at **$9.99/month**.
- Added a homepage section for the new **Knowledge Management & Notebook Advisory** service line.
- Added a homepage "ecosystem" section cross-linking climatographer.com, The Climate Web, Your Climate Toolbox, Your External Brains, and Climate Chess, each framed by who it's for.
- Sharpened the "why curation matters" messaging using the Climatographers' own system-rules documentation (the 48-hour data-doubling stat, the "Closed Circuit" AI framing, and the fact that shared Notebooks work on a free Gemini account even though they hold up to 600 sources).

## Content changes made vs. the old site
- Removed the duplicated hero/body content that appeared twice on every page (an artifact of the old page builder).
- Added a comparison of all three packs (Business / Downloadable / Library) to the homepage so visitors can self-select faster.
- Combined and cleaned up the two near-duplicate FAQ sections on Home and Library Packs into one clean set each.
- Added a footer section linking to the wider Climatographers family of sites (climatographer.com, The Climate Web, Your Climate Toolbox, Climate Chess) for credibility, without pulling focus from conversion.
- Cross-linked the "Climate Chess" Library topic to climatechess.com.
- Added a short "part of a broader body of work" paragraph to the About page tying Climate Notebooks to the rest of the ecosystem.
