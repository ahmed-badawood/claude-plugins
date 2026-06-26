<p align="center">
  <img src="icon.svg" width="120" alt="Sibawayh" />
</p>

<h1 align="center">سيبويه · sibawayh</h1>

<p align="center"><em>The grammarian for your Arabic.</em></p>

---

Named for [Sībawayh](https://en.wikipedia.org/wiki/Sibawayh) — the man who wrote *Al-Kitāb* ("The Book"), the work so definitive Arabic grammar still answers to it. He had one verdict for a sentence: **correct, or not.** This plugin is that verdict for your Arabic UI — a linter with a soul. It doesn't just translate; it tells you when your Arabic is secretly English wearing a thobe, and fixes it.

A [Claude Code](https://claude.com/claude-code) plugin bundling two skills:

| Skill | Layer | What it does |
|---|---|---|
| **designing-arabic-frontends** | the *rendering* | RTL layout, Arabic typography & fonts, Eastern/Western numerals, locale-aware dates & currency, bidi text, icon mirroring, RTL-safe Tailwind |
| **writing-eloquent-arabic** | the *wording* | flags ركيك / calqued Arabic copy and rewrites it بليغ — register, idiom, word-order, connector, and calque failure modes |

One builds Arabic that looks right; the other writes Arabic that *sounds* right. Both compose with `frontend-design` and `impeccable`.

## Why trust it

Both skills were built with TDD-for-documentation — every rule targets a failure caught in real agent testing, then re-verified by blind A/B until the failures disappeared. `writing-eloquent-arabic` went from a baseline where **10/10 strings came back weak** to a final blind A/B of **7 wins / 0 losses** (failure modes 11 → 2 vs. naive).

## Install

```bash
/plugin marketplace add ahmed-badawood/sibawayh
/plugin install sibawayh@sibawayh
```

Claude Code discovers both skills automatically. Each triggers on its own — Arabic UI work pulls in the design skill, Arabic copy pulls in the eloquence skill — and they follow the [Agent Skills spec](https://agentskills.io/specification), so they work with any agent that supports `SKILL.md`.

## License

[MIT](LICENSE)
