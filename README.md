# Stock & Visual Asset Sourcing

**Find, license, fetch, and curate stock photos that don't look like stock.** — built in-house by [Skill&nbsp;Me](https://skillme.dev/?utm_source=github&utm_medium=readme&utm_campaign=pack-stock-asset-sourcing).

Everything from "I need an image of X" to a cohesive, legally-clear set on the page. Pick the right library (free, curated, paid, or editorial) and craft the search; confirm the license and whether you need a model or property release; pull images programmatically through the Unsplash, Pexels, and Pixabay APIs with their attribution and hotlinking rules handled; and art-direct the result so it reads as an intentional brand, not a stock dump. Use when you need real photography for a hero, blog, ad, deck, social post, or product, and want to source it well, ship it legally, and make it look considered.

## Install

- **Claude, ChatGPT, Codex, Cursor (connector):** [install the whole pack from skillme.dev](https://skillme.dev/pack/stock-asset-sourcing?utm_source=github&utm_medium=readme&utm_campaign=pack-stock-asset-sourcing) — one connection, then ask for any skill by name.
- **As files for Codex, Cursor, or Claude Code:** `npx @skillme/cli add stock-photo-finder image-license-rights stock-photo-api visual-asset-curation --target all`
- **With the skills CLI:** `npx skills add SkillMedev/stock-asset-sourcing`
- **Manually:** copy any `skills/<slug>/SKILL.md` into `.agents/skills/`, `.cursor/skills/`, or `.claude/skills/`.

⭐ **If this is useful, star the repo** — it's how we gauge what to build next.

## Skills in this pack

- **[Find the Right Stock Photo](skills/stock-photo-finder/SKILL.md)** — Source the right stock photograph for a brief by picking the best library and crafting the search.
- **[Image License & Usage Rights](skills/image-license-rights/SKILL.md)** — Decides whether a specific image use is legally permitted, what the license obligates, and whether a model or property release is required - covering CC0 and Creative Commons variants, Unsplash/Pexels/Pixabay terms, royalty-free vs rights-managed, standard vs extended tiers, editorial-use-only, and AI-image caveats - and delivers a per-image license record.
- **[Stock Photo APIs](skills/stock-photo-api/SKILL.md)** — Integrates the Unsplash, Pexels, and Pixabay APIs in code - auth, search endpoints, rate limits, attribution, hotlinking versus caching rules, and the compliance obligations that get apps deactivated when skipped.
- **[Visual Asset Curation](skills/visual-asset-curation/SKILL.md)** — Art-direct a set of stock images so they look intentional and on-brand instead of like stock, and choose and sequence the final picks.

## License

MIT — see [LICENSE](LICENSE). Skills are portable `SKILL.md` files; the canonical
copies live in the [Skill&nbsp;Me catalog](https://skillme.dev/browse?utm_source=github&utm_medium=readme&utm_campaign=pack-stock-asset-sourcing).
