---
name: template-skill
description: Scaffold only — never invoke this skill. Copy this folder to .claude/skills/<new-skill-name>/ to start a new skill, then replace this description with what the skill does and when Claude should use it.
---

# <Skill Title>

Copy this folder to start a new skill. Then:

1. Rename the folder and the `name:` field to the new skill's kebab-case name.
2. Rewrite `description:` — it is the trigger. Say what the skill does AND when to use it, with the phrases a user would actually say.
3. Replace this body with imperative instructions. Keep it under 500 lines; push detail into `references/` files and executable helpers into `scripts/`.
4. For the full method (drafting, testing, eval loops), invoke the skill-creator skill or read docs/wiki/The-Complete-Guide-to-Building-Skill-for-Claude.md.
