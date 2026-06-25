# ahmed-badawood — Claude Code plugins

A [Claude Code](https://claude.com/claude-code) plugin marketplace. Add it once, install what you need.

```bash
/plugin marketplace add ahmed-badawood/claude-plugins
/plugin install arabic
```

## Plugins

### `arabic` — Arabic for Claude Code

Two complementary skills for building Arabic-first products. They cover different layers and compose with `frontend-design` / `impeccable`:

| Skill | Layer | Covers |
|---|---|---|
| **designing-arabic-frontends** | rendering | RTL layout, Arabic typography & fonts, Eastern/Western numerals, locale-aware dates/currency, bidi text, icon mirroring, RTL-safe Tailwind |
| **writing-eloquent-arabic** | wording | flags ركيك/calqued Arabic UI copy and rewrites it بليغ — register, idiom, word-order, connector, and calque failure modes |

Both were built with TDD-for-documentation: every rule targets a failure observed in real agent testing, and the prescriptions were re-verified by blind A/B until the failures disappeared.

Each skill triggers on its own and can also be installed standalone via the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add ahmed-badawood/designing-arabic-frontends
npx skills add ahmed-badawood/writing-eloquent-arabic
```

> Install the **plugin** or the **standalone skills**, not both at once — same skill name loaded twice collides.

## License

[MIT](LICENSE)
