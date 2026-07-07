# solulu-skills — Cowork plugin marketplace

A tiny marketplace so the **guizang-social-card** skill (by
[op7418](https://github.com/op7418/guizang-social-card-skill)) works in **Cowork chat**.

It does **not** copy the skill — it points at op7418's repo directly, so the skill
stays theirs and auto-updates when they push.

```
.claude-plugin/marketplace.json   # lists one plugin, sourced from op7418's GitHub repo (strict:false)
```

## Why this is needed

Cowork only loads skills that come from a **plugin installed via a marketplace**.
op7418's repo is a bare skill (just `SKILL.md` at the root — no `.claude-plugin/`),
so Cowork can't add it directly. This marketplace wraps it with one JSON file.

## Use it

1. Push this repo to GitHub (public is simplest so Cowork can read it):
   ```
   cd guizang-social-card-plugin
   gh repo create guizang-social-card-plugin --public --source=. --push
   #   or create the repo on github.com, then:
   #   git remote add origin git@github.com:<you>/guizang-social-card-plugin.git
   #   git branch -M main && git push -u origin main
   ```
2. In Cowork (or any Claude Code chat):
   ```
   /plugin marketplace add <your-username>/guizang-social-card-plugin
   ```
3. Install + reload:
   - Cowork: Customize → Plugins → **guizang-social-card** → Install
   - CLI: `/plugin install guizang-social-card@solulu-skills`
   - then `/reload-plugins`

`/guizang-social-card-skill` is now available in Cowork.

## Notes

- Because the plugin `source` is an external GitHub repo (not a relative path), you can
  even add this marketplace via a direct raw URL to `marketplace.json` (e.g. a gist) — no
  full repo required.
- `strict: false` lets the marketplace supply the metadata, since op7418's repo has no `plugin.json`.
- Respect the upstream `LICENSE` / `COMMERCIAL_LICENSING.md` in op7418's repo.
