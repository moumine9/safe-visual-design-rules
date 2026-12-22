# safe-visual-design-rules

A Claude Code skill: a checklist of low-risk visual design defaults (colour, contrast, typography, spacing, depth) adapted from Anthony Hobday's *"Visual design rules you can safely follow every time"*.

## Install

With the Skills CLI:

```bash
npx skills add moumine9/safe-visual-design-rules@safe-visual-design-rules
```

Add `-g` to install it for every project rather than the current one.

By hand, copy the skill folder into Claude Code's skills directory, then start a new session:

```bash
git clone https://github.com/moumine9/safe-visual-design-rules.git
# every project
mkdir -p ~/.claude/skills/safe-visual-design-rules && cp -R safe-visual-design-rules/skills/safe-visual-design-rules/. ~/.claude/skills/safe-visual-design-rules/
# or one project
mkdir -p <your-project>/.claude/skills/safe-visual-design-rules && cp -R safe-visual-design-rules/skills/safe-visual-design-rules/. <your-project>/.claude/skills/safe-visual-design-rules/
```

The repository has no `.claude-plugin/` manifest, so it is not installed with `/plugin install`.

## What it does

Triggers automatically when building, restyling, or reviewing any UI — landing pages, components, dashboards, design systems, CSS/Tailwind work — or when the user says something looks "off", "cheap", or "AI-generated".

Covers:
- Colour (neutrals, contrast, tinting)
- Typography (size, line length, tracking/leading)
- Layout, alignment, and spacing
- Depth and surfaces
- A full review checklist

## Source and attribution

The rules come from Anthony Hobday's *Visual design rules you can safely follow every time*:
https://anthonyhobday.com/sideprojects/saferules/. The skill paraphrases them and adds its own grouping, how-to-use
notes and review checklist; the original illustrates the rules with visual examples, so read it there too. This
project is not affiliated with or endorsed by Anthony Hobday. If you redistribute the skill, keep this credit and the
link, which also appear at the top of `SKILL.md`.
