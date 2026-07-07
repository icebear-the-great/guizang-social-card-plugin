# solulu-skills — Cowork plugin marketplace

A private Claude Code plugin marketplace so the **guizang-social-card** skill works in **Cowork chat** (and local Claude Code).

## What's inside

```
.claude-plugin/marketplace.json          # marketplace listing
plugins/guizang-social-card/
├── .claude-plugin/plugin.json           # plugin manifest
└── skills/guizang-social-card-skill/    # the actual skill (SKILL.md + assets/references/scripts)
```

## Install in Cowork

1. Push this repo to GitHub (see below).
2. In a Cowork chat (or Claude Code), add this repo as a marketplace:
   ```
   /plugin marketplace add <your-github-username>/guizang-social-card-plugin
   ```
3. Install the plugin:
   - **Cowork:** Customize menu → Plugins → find **guizang-social-card** → Install
   - **CLI:** `/plugin install guizang-social-card@solulu-skills`
4. Reload: `/reload-plugins`

Then `/guizang-social-card-skill` (the skill) is available in Cowork.

## Push to GitHub

```
cd guizang-social-card-plugin
gh repo create guizang-social-card-plugin --private --source=. --push
# or, without gh:
#   create an empty repo on github.com, then:
#   git remote add origin git@github.com:<you>/guizang-social-card-plugin.git
#   git push -u origin main
```

## Notes

- The skill's optional `validate-social-deck.mjs` needs Playwright at runtime; card generation itself does not.
- Original skill: https://github.com/op7418/guizang-social-card-skill — see `skills/guizang-social-card-skill/LICENSE` and `COMMERCIAL_LICENSING.md`.
